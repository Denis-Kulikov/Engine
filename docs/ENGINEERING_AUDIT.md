# Инженерный аудит Engine

**Репозиторий:** `Denis-Kulikov/Engine`

**Рабочая директория:** `C:\prog\Engine`

**Базовый коммит:** `9484c58`

**Язык:** C++20

**Графический API:** OpenGL

**Тип анализа:** статический аудит исходного кода

Анализ выполнен 13 декабря 2026 года по локальной рабочей копии, включая незакоммиченные изменения в `main.cpp`, `render.cpp`, `texture.cpp` и `tmodel.cpp`.

Я учитываю, что программа у тебя запускается и работает. Выявленные ниже проблемы разделены на существующие дефекты кода, потенциальные ошибки при определённых условиях и архитектурные ограничения дальнейшего развития.

Файлы не изменялись. Сборка, установка зависимостей и запуск программы не выполнялись. Поэтому производительность, фактическое потребление памяти и визуальная корректность рендеринга не измерялись.

---

## 1. Executive summary

Engine представляет собой собственный компонентный 3D-движок с реализацией forward-рендеринга, системой материалов, импортом моделей, скелетной анимацией, тенями, интеграцией Bullet Physics и отладочным интерфейсом ImGui.

Проект уже содержит значительную часть функциональности, необходимой для самостоятельного графического движка.

На данном этапе основная инженерная задача — закрепить существующую функциональность устойчивой архитектурой управления ресурсами и разделить игровую логику, данные сцены и графический API.

### 1.1. Общая оценка

| Подсистема | Состояние | Основание |
|---|---|---|
| Организация проекта | Хорошая основа | `src/CMakeLists.txt`, разделение на библиотеки |
| Компонентная архитектура | Развита | `Actor`, `Component`, `Scene` |
| OpenGL rendering | Реализован | `Mesh`, `Shader`, `Material`, `BufferManager` |
| Материалы | Реализованы | `Material::Bind`, `Mesh::LinkUniforms` |
| Освещение | Реализовано | `SceneLighting`, `LightsSSBO` |
| Shadow mapping | Реализован | `ShadowPointLight`, `ShadowDirectionalLight` |
| Импорт моделей | Реализован через Assimp | `AssimpMeshLoader` |
| Скелетная анимация | Присутствует в коде | `Skeleton`, `Animator`, skeletal-компоненты |
| Физика | Интегрирована, симуляция отключена в основном цикле | `BulletManager`, `Scene::Callback` |
| Управление памятью | Требует приоритетной доработки | `Actor`, `Scene`, `RigidTransform` |
| Управление GPU-ресурсами | Требует приоритетной доработки | `Shader::Delete`, `Mesh::InitBuffers` |
| Обработка ошибок | Частичная | `Shader::Compile`, `Texture::Load`, `AssimpMeshLoader::LoadMesh` |
| Независимость от графического API | Низкая | OpenGL непосредственно используется в компонентах и сцене |
| Готовность к Vulkan | Частичная | Есть подходящие структуры данных, отсутствует граница графического backend |
| Переносимость сборки | Ограниченная | Корневой `CMakeLists.txt`, абсолютные пути в `TModel` |

### 1.2. Главные инженерные выводы

1. **Наиболее опасные проблемы связаны с временем жизни объектов.** Обнаружено повторное освобождение физического тела и удаление производных объектов через базовый класс без виртуального деструктора.

2. **Фактические требования движка превышают запрашиваемую версию OpenGL.** Создаётся контекст 3.3 Core, тогда как часть шейдеров и функций требует возможностей OpenGL 4.3.

3. **Управление GPU-ресурсами не завершено.** Создание ресурсов реализовано значительно полнее их уничтожения.

4. **Рендеринг распределён между сценой, акторами, компонентами, материалами и геометрией.** Это основное препятствие для подключения Vulkan.

5. **Есть операции, выполняемые каждый кадр без необходимости.** Например, построение шести граней карты теней точечного источника при нулевом количестве активных точечных источников.

6. **Полная переработка движка не требуется.** Существующие `MeshData`, `Material`, `SceneLighting`, `Component`, `Transform` и загрузчики могут послужить основой дальнейшего развития.

---

## 2. Фактическая структура проекта

### 2.1. Директории

```text
Engine/
├── CMakeLists.txt
├── CMakePresets.json
├── README.md
│
├── include/
│   ├── GL/
│   ├── entities/
│   ├── managers/
│   ├── object/
│   └── scene/
│
├── src/
│   ├── main/
│   ├── managers/
│   │   ├── render/
│   │   └── window/
│   ├── entities/
│   │   └── templates/
│   ├── object/
│   │   ├── component/
│   │   ├── material/
│   │   ├── mesh/
│   │   │   ├── loader/
│   │   │   ├── primitive/
│   │   │   └── skeleton/
│   │   └── transform/
│   ├── scene/
│   │   ├── light/
│   │   └── shadow/
│   └── ui/
│
├── shaders/
│   ├── forward/
│   ├── shadow_map/
│   └── skybox/
│
├── assets/
├── external/
├── assimp/
├── lib/
├── build/
├── bin/
├── data/
└── docs/
```

Разделение исходного кода уже отражает логические подсистемы движка.

Особенно полезно выделение следующих частей:

- `object/mesh` — геометрия, загрузка и скелетные данные.
- `object/material` — программы шейдеров, материалы и текстуры.
- `object/transform` — пространственные преобразования.
- `object/component` — поведение компонентов.
- `scene/shadow` — специализированные теневые проходы.
- `managers/render` — инициализация графики и общие буферы.

**Источники:** [src/CMakeLists.txt](../src/CMakeLists.txt), [src/object/CMakeLists.txt](../src/object/CMakeLists.txt), [src/scene/CMakeLists.txt](../src/scene/CMakeLists.txt).

### Архитектурная оценка

Физическое разделение файлов уже достаточно хорошее. При этом логическая независимость модулей слабее, чем может показаться по структуре директорий.

Например, `ComponentMesh` непосредственно обращается к текущему окну, сцене, освещению, теням, материалам и OpenGL.

**Источник:** [src/object/component/template/mesh.cpp](../src/object/component/template/mesh.cpp), `ComponentMesh::Render`, `ComponentMesh::RenderShadowPass`.

---

### 2.2. Система сборки

Проект использует CMake с минимальной версией 3.20.

В корневом файле определены:

- стандарт C++20;
- обязательное использование выбранного стандарта;
- `CMAKE_BUILD_TYPE Release`;
- глобальные директории заголовков;
- директории поиска библиотек;
- подключение `src` и `external`.

**Источник:** [CMakeLists.txt](../CMakeLists.txt).

Исполняемый файл создаётся в [src/main/CMakeLists.txt](../src/main/CMakeLists.txt).

### Основные цели сборки

| Target | Назначение |
|---|---|
| `Engine` | Исполняемое приложение |
| `lib-manager` | Менеджеры основных подсистем |
| `lib-scene` | Сцена, камера, освещение, тени |
| `lib-component` | Компоненты объектов |
| `lib-mesh` | Геометрия, загрузка моделей, скелеты |
| `lib-material` | Материалы, шейдеры, текстуры |
| `lib-transform` | Пространственные преобразования |
| `lib-entities` | Игровые объекты |
| `lib-ui` | Пользовательский интерфейс |

Источники:

- [src/managers/CMakeLists.txt](../src/managers/CMakeLists.txt)
- [src/scene/CMakeLists.txt](../src/scene/CMakeLists.txt)
- [src/object/component/CMakeLists.txt](../src/object/component/CMakeLists.txt)
- [src/object/mesh/CMakeLists.txt](../src/object/mesh/CMakeLists.txt)

### Упрощённый граф зависимостей

```text
Engine
├── lib-scene
│   └── lib-manager
│
└── lib-manager
    ├── GLFW
    ├── GLEW
    ├── OpenGL
    ├── Bullet
    ├── ImGui
    ├── lib-ui
    └── lib-entities

lib-component
├── lib-transform
├── lib-material
└── lib-mesh
    ├── lib-material
    └── Assimp
```

Это частичное представление объявленных зависимостей CMake. Граф обращений между классами сложнее из-за использования глобальных менеджеров и статических данных.

---

### 2.3. Внешние зависимости

| Библиотека | Назначение | Подключение |
|---|---|---|
| GLFW | Окно, ввод, графический контекст | `external/glfw` |
| GLEW | Загрузка функций OpenGL | `glew32`, локальные заголовки |
| OpenGL | Графический API | `opengl32` |
| GLM | Векторы, матрицы, кватернионы | `external/glm` |
| Assimp | Импорт моделей и анимаций | `assimp-vc143-mtd` |
| Bullet Physics | Физический мир и тела | `external/bullet`, локальные библиотеки |
| Dear ImGui | Отладочный интерфейс | `external/imgui` |
| stb_image | Загрузка изображений | `external/stb_image` |
| stb_image_resize | Масштабирование изображений | `Texture::Load` |
| stb_image_write | Сохранение изображений и карт глубины | `SaveDepthCubeMap` |
| TinyGLTF | Альтернативный загрузчик моделей | Подключение зависимости присутствует, загрузчик исключён из `lib-mesh` |

**Источники:** [external/CMakeLists.txt](../external/CMakeLists.txt), [src/managers/CMakeLists.txt](../src/managers/CMakeLists.txt), [src/object/mesh/CMakeLists.txt](../src/object/mesh/CMakeLists.txt).

В отдельных файлах CMake закреплены версии:

- Bullet — `3.25`;
- TinyGLTF — `v2.9.6`;
- ImGui — `v1.92.3`.

### Проблемы воспроизводимости сборки

Сейчас используются одновременно несколько подходов к управлению зависимостями:

- `FetchContent`;
- локальные заголовочные файлы;
- предварительно собранные библиотеки;
- прямые пути в каталог `build/_deps`;
- локальные DLL.

В корневом `CMakeLists.txt` присутствуют прямые ссылки на:

- `build/_deps/bullet-src/src`;
- `build/_deps/imgui-src`;
- `build/_deps/glm-src`;
- `build/_deps/stb_image-src`;
- `build/_deps/tinygltf-src`.

Это связывает сборку с конкретным расположением build-директории.

Дополнительно `src/managers/CMakeLists.txt` использует библиотеки Bullet с суффиксом `_Debug`, а `src/object/mesh/CMakeLists.txt` — `assimp-vc143-mtd`.

Таким образом, конфигурации Debug и Release требуют отдельной проверки на совместимость библиотек и параметров CRT.

**Приоритет:** средний.

---

## 3. Архитектура движка

### 3.1. Общая схема

```mermaid
flowchart TD
    Main["main()"]
    WM["WindowManager"]
    RM["RenderManager"]
    BM["BulletManager"]
    TM["TimeManager"]
    UI["ImGuiManager"]

    Scene["Scene"]
    Actor["Actor"]
    Component["Component tree"]

    Camera["ComponentCamera"]
    MeshComponent["ComponentMesh"]
    Skeletal["Skeletal components"]
    Physics["Physics components"]

    Mesh["Mesh"]
    Material["Material"]
    Shader["Shader"]
    Texture["Texture"]

    Shadows["SceneShadow"]
    Lighting["SceneLighting"]
    Buffers["BufferManager"]

    GL["OpenGL"]

    Main --> WM
    Main --> RM
    Main --> BM
    Main --> TM
    Main --> UI
    Main --> Scene

    WM --> Scene
    Scene --> Actor
    Actor --> Component

    Component --> Camera
    Component --> MeshComponent
    Component --> Skeletal
    Component --> Physics

    Physics --> BM
    MeshComponent --> Mesh
    Skeletal --> Mesh

    Mesh --> Material
    Mesh --> Shader
    Material --> Texture

    Scene --> Shadows
    Scene --> Lighting
    Scene --> Buffers
    RM --> Buffers

    Mesh --> GL
    Material --> GL
    Shader --> GL
    Texture --> GL
    Shadows --> GL
    Buffers --> GL
    WM --> GL
```

Стрелки показывают основные зависимости и обращения. Они не означают, что каждый указанный объект владеет зависимым объектом.

**Источники:** `main()`, `Scene::Callback`, `Actor::Render`, `ComponentMesh::Render`, `Mesh::Bind`, `Material::Bind`, `SceneShadow::ShadowPass`.

---

### 3.2. Архитектурный стиль

Движок использует объектно-ориентированную компонентную архитектуру.

Основные элементы:

- `Scene` содержит игровые объекты.
- `Actor` представляет игровой объект.
- `Component` образует дерево компонентов.
- Компоненты содержат преобразования и специализированное поведение.
- Менеджеры предоставляют глобальный доступ к подсистемам.
- Графические ресурсы хранятся в статических кешах.

Это соответствует модели Actor–Component с иерархией преобразований.

Полноценная data-oriented ECS в рассмотренном коде не реализована. Обход выполняется через объекты и указатели, а поведение распределено по классам компонентов.

**Источники:**

- [include/entities/actor.hpp](../include/entities/actor.hpp)
- [src/entities/actor.cpp](../src/entities/actor.cpp)
- [src/object/component/component.cpp](../src/object/component/component.cpp)
- [src/scene/scene.cpp](../src/scene/scene.cpp)

Для текущих задач проекта переход на ECS не является обязательным условием дальнейшего развития или подключения Vulkan.

---

### 3.3. Основные подсистемы

### WindowManager

**Файлы:**

- [src/managers/window/window_manager.cpp](../src/managers/window/window_manager.cpp)
- [include/managers/window/window_manager.hpp](../include/managers/window/window_manager.hpp)

Ответственность:

- инициализация GLFW;
- настройка версии OpenGL;
- создание окон;
- выбор текущего окна;
- регистрация callback-функций ввода;
- управление активным framebuffer;
- переключение буферов;
- завершение GLFW.

Окна хранятся в контейнере `std::unique_ptr<Window>`, что является хорошим примером явного владения ресурсами.

Одновременно глобальный `curWindow` используется большим количеством подсистем.

Это создаёт зависимость рендеринга от понятия текущего окна и затрудняет независимую отрисовку нескольких сцен.

---

### RenderManager

**Файлы:**

- [src/managers/render/render.cpp](../src/managers/render/render.cpp)
- [include/managers/render/render.hpp](../include/managers/render/render.hpp)

Ответственность:

- инициализация GLEW;
- включение depth testing;
- установка цвета очистки;
- создание белой текстуры;
- создание программ теней;
- инициализация `BufferManager`;
- предоставление общих графических ресурсов.

В текущем коде `RenderManager` в основном выполняет начальную настройку графической подсистемы.

Управление кадром находится в `Scene::Callback`, управление проходами — в объектах теней, а отправка команд отрисовки — в компонентах и геометрии.

Поэтому `RenderManager` пока не является центральным координатором рендеринга.

---

### BufferManager

**Файлы:**

- [src/managers/render/buffer.cpp](../src/managers/render/buffer.cpp)
- [include/managers/render/buffer.hpp](../include/managers/render/buffer.hpp)

Ответственность:

- создание общих GPU-буферов;
- назначение binding points;
- хранение информации о буферах;
- обновление матриц камеры;
- передача данных освещения;
- передача матриц костей.

Это один из наиболее подходящих для дальнейшей абстракции элементов графической архитектуры.

Ресурсы уже имеют логические имена, типы и назначения.

Текущая реализация непосредственно оперирует `GLuint`, `GLsizeiptr`, `GLenum` и функциями OpenGL.

---

### BulletManager

**Файл:** [src/managers/bullet.cpp](../src/managers/bullet.cpp).

Создаёт основные объекты Bullet:

- collision configuration;
- dispatcher;
- broadphase;
- solver;
- dynamics world.

Устанавливается гравитация `(0, -9.81, 0)`.

Реализованы добавление и удаление физических тел, обновление AABB и выполнение шага симуляции.

В `Scene::Callback` вызов `BulletManager::StepSimulation(deltaTime)` закомментирован.

Следовательно, физический мир в текущем основном цикле создаётся, но регулярный шаг симуляции через этот путь не выполняется.

**Дополнительный источник:** [src/scene/scene.cpp](../src/scene/scene.cpp), `Scene::Callback`.

---

### ImGuiManager

**Файл:** [src/managers/window/imgui.cpp](../src/managers/window/imgui.cpp).

Выполняет:

- инициализацию ImGui;
- интеграцию с GLFW;
- подключение OpenGL3 backend;
- формирование UI-кадра;
- отрисовку данных ImGui;
- освобождение backend-ресурсов.

В `ImGuiManager::Initialize` непосредственно используются `ImGui_ImplGlfw_InitForOpenGL` и `ImGui_ImplOpenGL3_Init`.

Это отдельная точка зависимости от OpenGL при будущей миграции.

---

### GlobalState

**Файлы:**

- [include/managers/global.hpp](../include/managers/global.hpp)
- [src/managers/global.cpp](../src/managers/global.cpp)

Через глобальное состояние предоставляются:

- текущий игрок;
- флаг работы приложения;
- загрузчик моделей.

Фактически выбран `AssimpMeshLoader`.

Альтернативный `TinygltfMeshLoader` присутствует в исходниках, но его подключение в текущей конфигурации отключено.

Глобальный доступ упрощает использование подсистем в небольшом проекте, однако скрывает зависимости конструкторов и методов.

---

## 4. Инициализация и завершение работы

### 4.1. Точка входа

**Файл:** [src/main/main.cpp](../src/main/main.cpp), функция `main()`.

Текущая рабочая версия содержит полный цикл программы.

```text
main()
│
├── Настройка Windows-консоли и locale
│
├── WindowManager::Initialize()
│   ├── glfwInit
│   ├── Настройка OpenGL Core Profile
│   ├── Создание окна
│   ├── Активация контекста
│   └── Регистрация ввода
│
├── RenderManager::Initialize()
│   ├── glewExperimental
│   ├── glewInit
│   ├── Настройка depth testing
│   ├── Создание white texture
│   ├── Создание shadow shaders
│   └── BufferManager::Init
│
├── BulletManager::Initialize()
├── TimeManager::Initialize()
├── ImGuiManager::Initialize()
│
├── new Scene()
├── createScene()
│
├── Основной цикл
│
├── ImGuiManager::Dispose()
├── WindowManager::Dispose()
└── BulletManager::Dispose()
```

Порядок создания OpenGL-контекста и инициализации GLEW корректно выстроен по исходному коду.

В текущем `RenderManager::Initialize` уже присутствует установка `glewExperimental = GL_TRUE`.

**Источники:** [main.cpp](../src/main/main.cpp), [render.cpp](../src/managers/render/render.cpp), [window_manager.cpp](../src/managers/window/window_manager.cpp).

---

### 4.2. Создание сцены

Функция `createScene()` выполняет регистрацию ресурсов и создание объектов.

В текущем варианте вызывается инициализация:

- `Ghost`;
- `Skybox`;
- `StoneFloor`;
- `WoodenBox`;
- `TModel`.

В сцене создаются следующие экземпляры.

| Объект | Назначение |
|---|---|
| `Ghost` | Игрок и камера |
| `Skybox` | Фоновая геометрия |
| `TModel` | Импортированная модель GLB |
| `StoneFloor` | Поверхность пола |

Создание `WoodenBox`, `House`, `MatrixSkining` и `DualQuatSkining` в текущей демонстрационной сцене закомментировано.

`Skybox` хранится отдельно от основного массива `actors`.

**Источники:**

- [src/main/main.cpp](../src/main/main.cpp), `createScene`
- [Ghost.cpp](../src/entities/templates/playable/Ghost.cpp), `Ghost::Ghost`
- [tmodel.cpp](../src/entities/templates/mobs/tmodel.cpp), `TModel::Initialize`
- [stone_floor.cpp](../src/entities/templates/decor/stone_floor.cpp), `StoneFloor::Initialize`

---

### 4.3. Завершение работы

Текущий порядок:

1. Завершение ImGui.
2. Уничтожение окон и OpenGL-контекста.
3. Уничтожение Bullet world.

Обнаружены следующие пробелы:

- созданная через `new Scene()` сцена явно не удаляется;
- `Window::Dispose()` уничтожает GLFW-окно, но не освобождает `scene`;
- `RenderManager::Dispose()` пуст;
- `RenderManager::Dispose()` не вызывается в `main()`;
- явная очистка графических кешей в основном пути завершения отсутствует.

**Источники:**

- [main.cpp](../src/main/main.cpp), `main`
- [window.cpp](../src/managers/window/window.cpp), `Window::Dispose`
- [window.hpp](../include/managers/window/window.hpp), `Window::scene`
- [render.cpp](../src/managers/render/render.cpp), `RenderManager::Dispose`

Это объясняет, почему некоторые потенциальные ошибки деструкторов могут не проявляться при обычном завершении приложения.

---

## 5. Rendering pipeline

### 5.1. Общая последовательность кадра

Основной цикл находится в `main()`, а последовательность рендеринга сцены — в `Scene::Callback()`.

```mermaid
flowchart TD
    A["TimeManager::Update"]
    B["Scene::UpdateCamera"]
    C["BufferManager::Update"]
    D["Scene::DrawSkybox"]
    E["Player::MoveForward"]
    F["Scene::Update"]
    G["ShadowPointLight::ShadowPass"]
    H["ShadowDirectionalLight::ShadowPass"]
    I["Window::BindFrameBuffer"]
    J["Scene::Render"]
    K["ImGuiManager::Render"]
    L["glfwSwapBuffers"]
    M["glfwPollEvents"]
    N["glClear"]

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I --> J --> K
    K --> L --> M --> N
    N --> A
```

**Источники:**

- [src/main/main.cpp](../src/main/main.cpp), `main`
- [src/scene/scene.cpp](../src/scene/scene.cpp), `Scene::Callback`
- [scene_shadow.cpp](../src/scene/shadow/scene_shadow.cpp), `SceneShadow::ShadowPass`
- [window.cpp](../src/managers/window/window.cpp), `Window::SwapBuffer`

### Особенность порядка обновления

Камера и `MatricesUBO` обновляются до перемещения игрока и полного обновления дерева компонентов.

Если изменение положения игрока влияет на прикреплённую камеру, данные камеры могут соответствовать более раннему состоянию сцены в пределах кадра.

Это потенциальный источник рассогласования между движением и изображением. Фактическую заметность эффекта необходимо проверять при запуске.

---

### 5.2. OpenGL-контекст

В `WindowManager::Initialize()` установлен следующий профиль:

| Параметр | Значение |
|---|---|
| Major | 3 |
| Minor | 3 |
| Profile | Core |
| Resize | Отключён |
| Размер окна в `main()` | 1920 × 992 |

В `RenderManager::Initialize()` включается `GL_DEPTH_TEST`.

Цвет очистки устанавливается в `(0.12, 0.12, 0.12, 0.0)`.

**Источники:** [window_manager.cpp](../src/managers/window/window_manager.cpp), [render.cpp](../src/managers/render/render.cpp).

### Несоответствие графических требований

В проекте одновременно присутствуют GLSL 330 и GLSL 430.

| Файл | Версия |
|---|---|
| `shaders/shadow_map/perspective_vs.glsl` | 330 |
| `shaders/shadow_map/perspective_fs.glsl` | 330 |
| `shaders/shadow_map/ortho_vs.glsl` | 330 |
| `shaders/skybox/skybox_vs.glsl` | 330 |
| `shaders/forward/mesh_vs.glsl` | 430 |
| `shaders/forward/mesh_pbr_fs.glsl` | 430 |
| `shaders/skeletal_mesh_vs.glsl` | 430 |
| `shaders/big_skeletal_mesh_vs.glsl` | 430 |

Дополнительно используются:

- `GL_SHADER_STORAGE_BUFFER`;
- `glGetProgramInterfaceiv`;
- `glGetProgramResourceName`;
- `glGetProgramResourceIndex`;
- `glShaderStorageBlockBinding`.

**Источники:**

- [buffer.cpp](../src/managers/render/buffer.cpp), `BufferManager::CreateBuffer`
- [shader.cpp](../src/object/material/shader.cpp), `Shader::RegisterUBOs`
- [mesh_pbr_fs.glsl](../shaders/forward/mesh_pbr_fs.glsl)

Текущая успешная работа совместима с ситуацией, когда драйвер предоставляет контекст более высокой версии, чем запрошенная.

Однако исходный код не гарантирует получение необходимого набора возможностей на другой системе.

**Приоритет:** высокий.

---

## 6. Геометрия, VAO, VBO и EBO

### 6.1. Разделение MeshData и Mesh

**Файлы:**

- [mesh_data.hpp](../include/object/mesh/mesh_data.hpp)
- [mesh_data.cpp](../src/object/mesh/mesh_data.cpp)
- [mesh.hpp](../include/object/mesh/mesh.hpp)
- [mesh.cpp](../src/object/mesh/mesh.cpp)

В проекте уже существует полезное разделение геометрии на две части.

### MeshData

Содержит данные модели, используемые на CPU:

- позиции;
- нормали;
- текстурные координаты;
- индексы;
- описания частей модели;
- материалы частей модели.

### Mesh

Выполняет:

- создание VAO;
- выделение VBO;
- создание индексного буфера;
- настройку атрибутов;
- инициализацию материалов;
- привязку текстур;
- хранение программы шейдера.

`Mesh` может создаваться из подготовленного `MeshData` или через загрузку модели по пути.

Это хорошая исходная точка для разделения CPU-геометрии и backend-зависимых GPU-ресурсов.

---

### 6.2. Создание GPU-буферов

В `Mesh::InitBuffers()` создаются:

- один VAO;
- один EBO;
- набор VBO по количеству активных атрибутов программы.

В `Mesh::InitAttributes()` индексный буфер заполняется через `glBufferData`.

Для статической геометрии используются отдельные массивы:

- `aPosition`;
- `aTexCoord`;
- `aNormal`.

**Источник:** [mesh.cpp:103](../src/object/mesh/mesh.cpp#L103).

Фактическая организация данных соответствует раздельным буферам вершинных атрибутов.

```text
Mesh
│
├── VAO
│   ├── Attribute position ── VBO Positions
│   ├── Attribute UV ──────── VBO TexCoords
│   ├── Attribute normal ──── VBO Normals
│   └── Index buffer ──────── EBO
│
├── Shader
├── Material
└── MeshEntries
```

`Mesh::AddAttribute()` находит описание атрибута через данные, полученные из шейдера.

Для целочисленных атрибутов используется `glVertexAttribIPointer`, для остальных — `glVertexAttribPointer`.

Это позволяет задавать разные типы вершинных данных.

### Обнаруженная проблема

В `Mesh::InitBuffers()` выполняется изменение размера `vbos` через `resize()`.

Затем `Mesh::AddAttribute()` добавляет элементы через `push_back()`.

В результате контейнер содержит предварительно созданные элементы и дополнительные записи атрибутов.

**Источник:** [mesh.cpp](../src/object/mesh/mesh.cpp), `Mesh::InitBuffers`, `Mesh::AddAttribute`.

Это создаёт расхождение между фактическим количеством атрибутов и размером контейнера описаний VBO.

**Приоритет:** средний.

---

### 6.3. Индексная отрисовка

Отрисовка части модели реализована через:

**Источник:** [mesh_data.cpp](../src/object/mesh/mesh_data.cpp), `MeshData::MeshEntry::Draw`.

Используется `glDrawElementsBaseVertex`.

Параметры части геометрии:

| Поле | Назначение |
|---|---|
| `NumIndices` | Количество индексов |
| `BaseIndex` | Начальное смещение в индексном буфере |
| `BaseVertex` | Смещение вершин |
| `material` | Материал части модели |

Такая организация позволяет хранить несколько частей модели в общих GPU-буферах.

Это также удобное представление для дальнейшего переноса на Vulkan, где аналогичные параметры могут быть сохранены в описании индексной команды отрисовки.

Архитектурное ограничение состоит в том, что `MeshData::MeshEntry` самостоятельно вызывает OpenGL. В результате структура данных модели содержит зависимость от конкретного графического API.

---

## 7. Шейдерная система

### 7.1. Управление программами

**Файлы:**

- [shader.hpp](../include/object/material/shader.hpp)
- [shader.cpp](../src/object/material/shader.cpp)

Последовательность создания `Shader`:

```text
Shader::Shader
│
├── Link
│   ├── glCreateProgram
│   ├── Compile fragment shader
│   ├── Compile vertex shader
│   ├── glAttachShader
│   └── glLinkProgram
│
├── RegisterAttributes
├── RegisterUniforms
└── RegisterUBOs
```

Реализованы:

- чтение исходников GLSL из файлов;
- компиляция;
- линковка;
- получение журналов ошибок;
- получение активных атрибутов;
- получение uniform-параметров;
- поиск uniform-блоков;
- поиск storage-блоков;
- автоматическое назначение bindings;
- кеширование программ по имени.

### Сильная сторона

`Shader` уже выполняет часть работы, аналогичной shader reflection.

Вместо ручного описания каждого активного параметра информация извлекается из скомпилированной программы.

Эти данные используются другими подсистемами, прежде всего `Mesh::LinkUniforms` и `Material::Bind`.

**Источники:** [shader.cpp](../src/object/material/shader.cpp), [mesh.cpp](../src/object/mesh/mesh.cpp), [material.cpp](../src/object/material/material.cpp).

---

### 7.2. Ошибки управления программами

### Ошибка удаления ресурсов

В `Shader::Delete()` после проверки через `glIsProgram` вызывается `glDeleteTextures`.

В `Shader::ClearСache()` программа проверяется через `glIsTexture`, после чего используется `glDeleteShader`.

**Источник:** [shader.cpp:185](../src/object/material/shader.cpp#L185).

Это три разных типа объектов OpenGL:

| Объект | Правильная операция уничтожения |
|---|---|
| Texture | `glDeleteTextures` |
| Shader object | `glDeleteShader` |
| Program object | `glDeleteProgram` |

Последствия существующей реализации:

- программа может оставаться выделенной;
- при совпадении числовых идентификаторов возможно удаление посторонней текстуры;
- очистка кеша не гарантирует освобождение программы;
- диагностика жизненного цикла ресурсов становится ненадёжной.

**Приоритет:** критический для очистки и повторной загрузки ресурсов.

В текущем `main()` вызов этих функций очистки не обнаружен, поэтому это не утверждение о причине существующего падения.

### Время жизни скомпилированных shader objects

В `Shader::Link()` удаление отдельных shader objects находится внутри ветки неудачной линковки.

При успешной линковке соответствующего удаления в этой функции нет.

**Источник:** [shader.cpp:16](../src/object/material/shader.cpp#L16), `Shader::Link`.

При многократном создании и замене программ это приводит к накоплению объектов, которые приложение не освобождает явно.

### Поведение при ошибках компиляции

`Shader::Compile()` возвращает созданный shader ID даже при отрицательном `GL_COMPILE_STATUS`.

При невозможности открытия файла возвращается `0`.

`Shader::Link()` продолжает процедуру связывания, а конструктор затем выполняет регистрацию атрибутов и uniform-параметров.

**Источник:** [shader.cpp:60](../src/object/material/shader.cpp#L60).

Таким образом, ошибка создания ресурса не останавливает его дальнейшее использование на уровне класса.

---

## 8. Материалы и текстуры

### 8.1. Material

**Файлы:**

- [material.hpp](../include/object/material/material.hpp)
- [material.cpp](../src/object/material/material.cpp)

Материал отвечает за:

- хранение значений параметров;
- сопоставление имён с uniform-переменными;
- хранение texture units;
- привязку текстур;
- отправку параметров GLSL;
- отображение части параметров в UI.

Использование `std::visit` для обработки различных значений материала является хорошим применением современного C++.

`Mesh::LinkUniforms()` создаёт набор значений материала на основании типов активных uniform-переменных.

Поддерживаются различные скалярные, векторные и матричные типы, а также данные для dual quaternion skinning.

**Источники:** `Material::Bind`, `Material::Set`, `Material::UploadUniform`, `Mesh::LinkUniforms`.

### Архитектурное ограничение

Сейчас `Material` объединяет:

- данные материала;
- выполнение OpenGL-команд;
- поддержку отладочного интерфейса.

Это три разные ответственности.

Для второго графического backend желательно сохранить данные параметров материала и отделить их отправку в конкретный API.

---

### 8.2. Повторные привязки материалов

В `Mesh::Bind()` выполняется:

- привязка шейдера;
- привязка геометрии;
- привязка общего материала.

Затем `ComponentMesh::Render()` внутри цикла по `m_Entries` снова привязывает общий материал и материал отдельной части модели.

**Источники:**

- [mesh.cpp](../src/object/mesh/mesh.cpp), `Mesh::Bind`
- [component/template/mesh.cpp](../src/object/component/template/mesh.cpp), `ComponentMesh::Render`

Таким образом, общий материал привязывается как минимум один дополнительный раз перед циклом.

При большом количестве частей модели это увеличивает число:

- поисков uniform-параметров;
- вызовов `glUniform`;
- переключений текстур;
- операций с контейнерами.

Фактическое влияние на время кадра требует профилирования.

**Приоритет:** средний.

---

### 8.3. Texture

**Файл:** [texture.cpp](../src/object/material/texture.cpp).

Поддерживаются:

- загрузка изображения по пути;
- загрузка встроенной текстуры Assimp;
- создание обёртки для существующего texture ID;
- кеширование;
- поиск;
- удаление;
- генерация mipmaps.

Для обычной текстуры последовательность следующая:

```text
stbi_load
    ↓
Определение размеров
    ↓
Округление до степени двойки
    ↓
Выделение нового массива
    ↓
stbir_resize_uint8
    ↓
glGenTextures
    ↓
glTexImage2D
    ↓
glTexParameteri
    ↓
Освобождение CPU-данных
    ↓
glGenerateMipmap
```

**Источник:** [texture.cpp:88](../src/object/material/texture.cpp#L88), `Texture::Load(std::string)`.

### Проблема №1. Повторная ошибка загрузки

При отсутствии основной текстуры выполняется попытка загрузить `assets/img/white.png`.

После повторной загрузки отсутствует проверка результата перед использованием размеров изображения.

Если резервная текстура также отсутствует, дальнейшие вычисления могут использовать неинициализированные размеры.

Это уже потенциальное неопределённое поведение C++.

**Приоритет:** высокий.

### Проблема №2. Количество каналов изображения

Формат выбирается по условию:

- четыре канала — RGBA;
- остальные варианты — RGB.

При этом размер массива вычисляется на основании фактического количества каналов `n`.

Для изображений с одним или двумя каналами формат загрузки в OpenGL может не соответствовать размеру подготовленного массива.

Дополнительно необходимо учитывать выравнивание строк при загрузке RGB-изображений.

**Источник:** `Texture::Load(std::string)`, участок перед `glTexImage2D`.

**Приоритет:** высокий.

### Проблема №3. Обязательное масштабирование

Размеры округляются до ближайшей большей степени двойки независимо от исходного разрешения.

Например:

| Исходное изображение | Результат |
|---|---|
| 512 × 512 | 512 × 512 |
| 1000 × 1000 | 1024 × 1024 |
| 1920 × 1080 | 2048 × 2048 |
| 2049 × 2049 | 4096 × 4096 |

Такой подход увеличивает объём передаваемых данных и может изменять пропорции изображения.

Для текстуры 1920 × 1080 количество пикселей после преобразования увеличивается примерно вдвое.

**Источник:** [texture.cpp](../src/object/material/texture.cpp), вычисление `new_x` и `new_y`.

**Приоритет:** средний.

### Проблема №4. Смешанное владение texture ID

Класс `Texture` используется и для самостоятельно загруженных изображений, и для уже существующих текстур карт глубины.

Например:

- `ShadowDirectionalLight` создаёт GPU-текстуру глубины;
- затем передаёт её ID в кеш `Texture`;
- `Texture::Delete` способен удалить этот ID.

**Источники:** [shadow_directional_light.cpp](../src/scene/shadow/shadow_directional_light.cpp), [shadow_point_light.cpp](../src/scene/shadow/shadow_point_light.cpp), [texture.cpp](../src/object/material/texture.cpp).

Владение ресурсом между системой теней и кешем текстур необходимо определить явно.

---

## 9. Общие GPU-буферы

### 9.1. Реализованные буферы

`BufferManager::Init()` создаёт три основных буфера.

| Имя | Тип | Содержимое |
|---|---|---|
| `Matrices` | UBO | Проекция, вид, положение камеры |
| `Lights` | SSBO | Источники освещения |
| `BonesData` | SSBO | Матрицы костей |

**Источники:**

- [buffer.cpp](../src/managers/render/buffer.cpp)
- [buffer.hpp](../include/managers/render/buffer.hpp)

Для выделения памяти используется `GL_DYNAMIC_DRAW`.

Обновление выполняется через `glBufferSubData`.

---

### 9.2. Камера

`BufferManager::Update()` получает матрицы непосредственно через цепочку:

```text
WindowManager
    → curWindow
        → scene
            → curCamera
                → Proj
                → View
                → GetGlobalPosition()
```

**Источник:** [buffer.cpp](../src/managers/render/buffer.cpp), `BufferManager::Update`.

Это важный пример архитектурной связанности.

Низкоуровневый менеджер GPU-буферов знает:

- об окнах;
- о сцене;
- о текущей камере;
- о способе хранения камеры.

Для выделения графического backend достаточно будет передавать ему подготовленные данные камеры.

### Потенциальная ошибка

`Scene::UpdateCamera()` проверяет `curCamera` на `nullptr`.

Следующий вызов `BufferManager::Update()` разыменовывает камеру без такой проверки.

Следовательно, создание сцены без установленной камеры может привести к аварийному завершению.

В текущей демонстрационной сцене камера создаётся в `Ghost::Ghost()`.

**Источники:** [scene.cpp](../src/scene/scene.cpp), [buffer.cpp](../src/managers/render/buffer.cpp), [Ghost.cpp](../src/entities/templates/playable/Ghost.cpp).

---

### 9.3. Освещение

`SceneLighting` содержит структуру `LightsSSBO`.

В неё входят:

- количество точечных источников;
- количество прожекторов;
- количество направленных источников;
- массив точечных источников;
- направленный источник.

GLSL использует блок `Lights` с `std430` и binding 1.

**Источники:**

- [scene_lighting.hpp](../include/scene/light/scene_lighting.hpp)
- [scene_lighting.cpp](../src/scene/light/scene_lighting.cpp)
- [mesh_pbr_fs.glsl](../shaders/forward/mesh_pbr_fs.glsl)

В текущей реализации `Scene::Scene()` вызывает загрузку освещения в SSBO после `lighting.Initialize()`.

В рассмотренном основном пути кадра повторное обновление `LightsSSBO` не обнаружено.

Если параметры света изменяются только на CPU после создания сцены, необходимо обеспечить соответствующее обновление GPU-буфера.

---

### 9.4. Данные костей

В `BonesDataSSBO` предусмотрено хранение 320 матриц.

`BufferManager::UpdateBonesDataSSBO()` ограничивает количество загружаемых элементов максимальным размером.

**Источники:**

- [buffer.hpp](../include/managers/render/buffer.hpp)
- [buffer.cpp](../src/managers/render/buffer.cpp)
- [skeletal_matrix_mesh.cpp](../src/object/component/template/skeletal_matrix_mesh.cpp)

Ограничение предотвращает запись данных сверх выделенного размера через этот метод, однако модели с большим количеством костей требуют отдельной проверки допустимости индексов и явной диагностики ограничения.

---

## 10. Framebuffers и shadow mapping

### 10.1. Архитектура теней

Система разделена на три основных класса:

| Класс | Назначение |
|---|---|
| `SceneShadow` | Координация теневых проходов |
| `ShadowPointLight` | Карта глубины точечного источника |
| `ShadowDirectionalLight` | Карта глубины направленного источника |

**Файлы:**

- [scene_shadow.cpp](../src/scene/shadow/scene_shadow.cpp)
- [shadow_point_light.cpp](../src/scene/shadow/shadow_point_light.cpp)
- [shadow_directional_light.cpp](../src/scene/shadow/shadow_directional_light.cpp)

Это удачное выделение специализированной функциональности в отдельные классы.

---

### 10.2. Направленный источник света

`ShadowDirectionalLight` создаёт:

- framebuffer;
- двумерную текстуру глубины;
- depth attachment;
- параметры фильтрации;
- режим ограничения координат с цветом границы.

Цветовые операции framebuffer отключаются через `GL_NONE`.

Параметры проекции в текущей реализации:

| Параметр | Значение |
|---|---:|
| Near | 2 |
| Far | 24 |
| Ortho size | 20 |
| Центр | `(0, 0, 0)` |

В `ShadowDirectionalLight::ShadowPass()`:

1. Нормализуется направление света.
2. Вычисляется позиция источника.
3. Строится матрица вида.
4. Строится ортографическая проекция.
5. Формируется `lightSpaceMatrix`.
6. Активируется теневой framebuffer.
7. Очищается глубина.
8. Выполняется обход акторов.

**Источник:** [shadow_directional_light.cpp](../src/scene/shadow/shadow_directional_light.cpp).

### Ограничение

Область направленной карты теней привязана к началу координат.

В метод передаётся параметр `offset`, но в вычислении `target` он не используется.

При перемещении камеры или объектов далеко от начала координат текущая область покрытия теней может оказаться недостаточной.

---

### 10.3. Точечный источник света

`ShadowPointLight` создаёт depth cubemap с шестью гранями.

Используется перспективная проекция:

- FOV — 90°;
- aspect ratio — 1;
- near — 1;
- far — 32.

Затем формируются шесть матриц для направлений:

```text
          +Y
           │
           │
    -X ─── ● ─── +X
          ╱│╲
        +Z │ -Z
           │
          -Y
```

Для каждой грани:

- выбирается соответствующий attachment;
- очищается depth buffer;
- выполняется обход всех акторов;
- вызывается `Actor::RenderShadowPass`.

**Источник:** [shadow_point_light.cpp](../src/scene/shadow/shadow_point_light.cpp), `ShadowPointLight::ShadowPass`.

В [perspective_fs.glsl](../shaders/shadow_map/perspective_fs.glsl) глубина вычисляется через расстояние между мировой позицией фрагмента и источником света, нормализованное на `farPlane`.

В [mesh_pbr_fs.glsl](../shaders/forward/mesh_pbr_fs.glsl) функция `SampleShadowCube()` использует показатели глубины cubemap для определения затенения.

---

### 10.4. Существенная лишняя работа в текущей сцене

В `SceneLighting::Initialize()` задано:

- `numPointLights = 0`;
- `numDirectionalLights = 1`.

При этом элемент `pointLights[0]` заполняется данными.

В `SceneShadow::ShadowPass()` всегда вызывается построение точечной карты теней для `pointLights[0]`.

В PBR fragment shader цикл точечного освещения ограничивается `numPointLights`.

**Источники:**

- [scene_lighting.cpp](../src/scene/light/scene_lighting.cpp)
- [scene_shadow.cpp](../src/scene/shadow/scene_shadow.cpp)
- [shadow_point_light.cpp](../src/scene/shadow/shadow_point_light.cpp)
- [mesh_pbr_fs.glsl](../shaders/forward/mesh_pbr_fs.glsl)

В результате в текущей конфигурации выполняется следующее количество обходов массива акторов для графических проходов:

| Проход | Обходов `actors` за кадр |
|---|---:|
| Point shadow +X | 1 |
| Point shadow −X | 1 |
| Point shadow +Y | 1 |
| Point shadow −Y | 1 |
| Point shadow +Z | 1 |
| Point shadow −Z | 1 |
| Directional shadow | 1 |
| Основной проход | 1 |
| **Итого** | **8** |

Стоимость каждого обхода зависит от компонентов и количества частей моделей. Эти восемь обходов не означают восемь одинаковых по стоимости кадров.

Тем не менее шесть обходов принадлежат точечному освещению, которое текущий PBR-шейдер при нулевом счётчике не использует.

**Приоритет оптимизации:** высокий.

Это одна из первых оптимизаций, которую имеет смысл выполнить до перехода на Vulkan.

---

### 10.5. Отладочное чтение GPU

В конце `ShadowPointLight::ShadowPass()` находится локальный статический флаг, инициирующий однократное сохранение cubemap.

Функция `SaveDepthCubeMap()` выполняет:

- чтение данных с GPU через `glGetTexImage`;
- обработку данных на CPU;
- запись шести PNG-файлов.

**Источник:** [shadow_point_light.cpp](../src/scene/shadow/shadow_point_light.cpp), `SaveDepthCubeMap`, `ShadowPointLight::ShadowPass`.

Это может увеличивать время первого кадра из-за синхронизации CPU/GPU и файлового ввода-вывода.

Такую функциональность целесообразно отделить от обычного пути рендеринга и включать по отладочной команде.

---

### 10.6. Проверка framebuffer

В рассмотренных конструкторах `ShadowPointLight` и `ShadowDirectionalLight` отсутствует проверка полноты framebuffer через `glCheckFramebufferStatus`.

Если создание attachment окажется некорректным, движок продолжит выполнение теневых проходов.

**Приоритет:** средний.

---

## 11. Forward rendering и освещение

Основная программа материалов создаётся из:

- [shaders/forward/mesh_vs.glsl](../shaders/forward/mesh_vs.glsl)
- [shaders/forward/mesh_pbr_fs.glsl](../shaders/forward/mesh_pbr_fs.glsl)

Она используется, в частности, в `TModel::Initialize()` и `StoneFloor::Initialize()`.

### 11.1. Реализованные элементы

В fragment shader присутствуют:

- чтение albedo;
- нормали;
- направление наблюдения;
- параметры metallic и roughness;
- вычисления Cook–Torrance GGX;
- точечное освещение;
- направленное освещение;
- затухание точечного источника;
- обработка направленных теней;
- выборки depth cubemap;
- фильтрация теней.

**Источник:** `mesh_pbr_fs.glsl`, функции `CookTorrance_GGX`, `ShadowCalculation`, `SampleShadowCube`, `main`.

Движок содержит собственную реализацию forward shading с PBR-элементами.

Наличие полноценного IBL, deferred rendering, G-buffer или отдельного HDR post-processing pipeline в рассмотренном активном пути рендеринга не подтверждено.

### 11.2. Несогласованность параметров освещения

В цикле точечных источников `mesh_pbr_fs.glsl` используются данные:

- `dirLights.color` при вычислении ambient;
- `dirLights.intensity` при вычислении освещения точечного источника.

При этом структура `PointLight` содержит собственное поле `intensity`.

**Источник:** [mesh_pbr_fs.glsl:194](../shaders/forward/mesh_pbr_fs.glsl#L194), `main`.

Это связывает параметры точечного света с направленным источником. При изменении интенсивности направленного света результат точечного освещения также может измениться.

В текущей сцене существующая ветка не выполняется из-за `numPointLights = 0`.

**Приоритет:** средний.

---

## 12. Компоненты, трансформации и анимация

### 12.1. Actor

**Файлы:** [actor.hpp](../include/entities/actor.hpp), [actor.cpp](../src/entities/actor.cpp).

`Actor` является базовым классом игровых объектов.

Предоставляет:

- имя;
- направление движения;
- скорость;
- перемещение;
- вращение;
- масштабирование;
- создание компонентов;
- графический проход;
- теневой проход.

Присутствуют два корня:

- `rootComponent`;
- `rootDualQuat`.

### Особенность

`Actor::Render()` выполняет обновление дерева преобразований перед рендерингом.

`Actor::RenderShadowPass()` также выполняет обновление дерева преобразований.

Следовательно, один и тот же актор может повторно пересчитывать матрицы при каждом графическом проходе.

При существующих шести point shadow passes, одном directional pass и основном проходе это создаёт возможность восьми пересчётов дерева за кадр.

**Источник:** [actor.cpp](../src/entities/actor.cpp), `Actor::Render`, `Actor::RenderShadowPass`.

Это особенно важно для будущих сложных иерархий.

---

### 12.2. Component

**Файл:** [component.cpp](../src/object/component/component.cpp).

Компонентная система поддерживает:

- локальные преобразования;
- глобальные преобразования;
- родительские связи;
- дочерние элементы;
- рекурсивное обновление;
- построение матриц;
- отдельную обработку масштаба.

В `Component::UpdateMatrixTree()` отдельно обрабатываются translation, rotation и scale.

Это позволяет контролировать распространение преобразований по иерархии.

### Владение преобразованиями

Некоторые конструкторы используют один и тот же объект в качестве локального и глобального преобразования.

Другие выделяют отдельный глобальный `Transform`.

Деструктор проверяет совпадение указателей перед освобождением.

Это показывает, что различие между общими и отдельными преобразованиями учитывается, однако модель владения остаётся ручной.

**Источник:** `Component::Component`, `Component::~Component`.

---

### 12.3. Камера

`Ghost::Ghost()` создаёт:

- корневой `ComponentPoint`;
- дочерний `ComponentCamera`;
- перспективную проекцию;
- регистрацию камеры в сцене.

**Источник:** [Ghost.cpp](../src/entities/templates/playable/Ghost.cpp).

Текущие параметры перспективы:

| Параметр | Значение |
|---|---:|
| FOV | 90° |
| Near | 0.5 |
| Far | 512 |

`Scene::UpdateCamera()` обновляет направление, матрицу вида и комбинированную матрицу.

**Источник:** [scene.cpp](../src/scene/scene.cpp).

Камера уже достаточно хорошо выделена как самостоятельная сущность, чтобы сохранить её при изменении графического backend.

---

### 12.4. Скелетная анимация

В проекте присутствуют отдельные реализации:

- `SkeletalMesh`;
- `Skeleton`;
- `Animator`;
- `SkeletalAnimation`;
- `ComponentSkeletalMatrixMesh`;
- `ComponentSkeletalDQMesh`;
- `ComponentDualQuat`.

**Источники:**

- [skeletal_mesh.cpp](../src/object/mesh/skeletal_mesh.cpp)
- [skeleton.cpp](../src/object/mesh/skeleton/skeleton.cpp)
- [animator.cpp](../src/object/mesh/skeleton/animation/animator.cpp)
- [skeletal_animation.cpp](../src/object/mesh/skeleton/animation/skeletal_animation.cpp)
- [skeletal_matrix_mesh.cpp](../src/object/component/template/skeletal_matrix_mesh.cpp)
- [skeletal_dq_mesh.cpp](../src/object/component/template/skeletal_dq_mesh.cpp)

В CMake оба skeletal-компонента включены в сборку.

**Источник:** [src/object/component/CMakeLists.txt](../src/object/component/CMakeLists.txt).

Поддерживаются отдельные пути обработки матричного и dual quaternion skinning.

В `ComponentSkeletalMatrixMesh::Render()` выполняется загрузка преобразований костей в общий SSBO.

В текущем `createScene()` специализированные демонстрационные объекты `MatrixSkining` и `DualQuatSkining` не создаются.

Следовательно, по текущей сцене нельзя сделать вывод о фактической визуальной корректности обеих реализаций.

### Архитектурная проблема теневого прохода Dual Quaternion

В `Actor::RenderShadowPass()` для `rootComponent` вызывается специализированный `RenderTreeShadowPass()`.

Для `rootDualQuat` вызывается обычный `RenderTree()`.

**Источник:** [actor.cpp](../src/entities/actor.cpp), `Actor::RenderShadowPass`.

Это создаёт различие между матричным и dual quaternion путями рендеринга теней. Корректность соответствующего теневого прохода необходимо проверить отдельно.

---

## 13. Импорт моделей и система ресурсов

### 13.1. Загрузчики

В проекте присутствует интерфейс `IMeshLoader`.

Текущая реализация, выбранная в `GlobalState`, — `AssimpMeshLoader`.

Также существует `TinygltfMeshLoader`, однако соответствующий `.cpp` закомментирован в списке исходников `lib-mesh`.

**Источники:**

- [global.hpp](../include/managers/global.hpp)
- [assimp_mesh_loader.cpp](../src/object/mesh/loader/assimp_mesh_loader.cpp)
- [tinygltf_mesh_loader.cpp](../src/object/mesh/loader/tinygltf_mesh_loader.cpp)
- [src/object/mesh/CMakeLists.txt](../src/object/mesh/CMakeLists.txt)

Наличие интерфейса загрузчика — хороший архитектурный пример для будущего выделения графического backend.

---

### 13.2. Ошибка результата загрузки Assimp

Обе перегрузки `AssimpMeshLoader::LoadMesh()` возвращают `false` в конце функции.

Это происходит и после успешного получения `aiScene` и вызова `InitFromScene()`.

**Источник:** [assimp_mesh_loader.cpp:10](../src/object/mesh/loader/assimp_mesh_loader.cpp#L10).

Дополнительно:

- `Mesh::Mesh(path, shader)` игнорирует возвращаемое значение;
- после вызова загрузчика продолжается создание GPU-буферов;
- аналогичная схема присутствует в `SkeletalMesh`.

**Источники:** [mesh.cpp](../src/object/mesh/mesh.cpp), [skeletal_mesh.cpp](../src/object/mesh/skeletal_mesh.cpp).

Поэтому модель может успешно отображаться в текущей программе, хотя API загрузчика сообщает об ошибке.

Это существенный дефект контракта функции.

**Приоритет:** высокий.

---

### 13.3. Зависимость загрузчика от GPU

При обработке материалов `AssimpMeshLoader` непосредственно вызывает `Texture::Create()`.

**Источник:** [assimp_mesh_loader.cpp](../src/object/mesh/loader/assimp_mesh_loader.cpp), `AssimpMeshLoader::InitMaterials`.

Следовательно, загрузка модели включает создание графических ресурсов.

Это ограничивает:

- независимую загрузку моделей без OpenGL;
- фоновое чтение ресурсов;
- автоматические тесты импортера;
- подключение другого графического API.

Для Vulkan полезно сохранить обработку Assimp и отделить извлечение данных изображений от их загрузки на GPU.

---

### 13.4. Абсолютный путь к модели

В текущем `TModel::Initialize()` жёстко задан путь:

`C:\prog\Engine\build\src\main\assets\model\zhu\zhu_main\zhu_main.glb`

**Источник:** [tmodel.cpp](../src/entities/templates/mobs/tmodel.cpp).

Одновременно большинство других ресурсов загружается по относительным путям:

- `assets/img/white.png`;
- `assets/img/floor.jpg`;
- `shaders/forward/...`;
- `shaders/shadow_map/...`.

В результате используются разные правила разрешения путей.

Это непосредственно связано с ранее возникшими у тебя проблемами поиска шейдеров и текстур.

**Приоритет:** высокий для переносимости проекта.

---

## 14. C++ engineering quality

### 14.1. Положительные стороны

В проекте уже применяются современные возможности C++.

| Механизм | Пример |
|---|---|
| `std::unique_ptr` | Хранение окон в `WindowManager` |
| `std::shared_ptr` | Материалы и скелеты |
| `std::variant` и `std::visit` | Обработка параметров материалов |
| `std::array` | Данные света и костей |
| `std::unordered_map` | Кеши и таблицы ресурсов |
| `try_emplace` | Создание кешируемых ресурсов |
| Structured bindings | Обработка контейнеров |
| Variadic templates | `Actor::CreateComponent` |
| Perfect forwarding | Передача параметров компонентам |
| `static_assert` | Проверка типа создаваемого компонента |
| `inline static` | Общие данные классов |

**Источники:** [actor.hpp](../include/entities/actor.hpp), [window_manager.hpp](../include/managers/window/window_manager.hpp), [material.cpp](../src/object/material/material.cpp), [shader.cpp](../src/object/material/shader.cpp), [buffer.hpp](../include/managers/render/buffer.hpp).

У проекта уже есть хорошая основа для последовательного перехода к RAII.

---

### 14.2. Фактическая модель владения

| Ресурс | Создание | Предполагаемый владелец по коду | Состояние освобождения |
|---|---|---|---|
| GLFW window | `Window` | `Window` | Есть `Dispose` и деструктор |
| Объекты `Window` | `WindowManager` | `unique_ptr` | Владение выражено явно |
| `Scene` | `main()` | `Window::scene` хранит сырой указатель | Явное удаление не найдено |
| `Actor` | `createScene()` | `Scene::actors` | Деструктор сцены пытается удалить |
| `Skybox` | `createScene()` | Отдельный указатель сцены | Удаление в `Scene::~Scene` отсутствует |
| `Component` | `Actor::CreateComponent` | Не выражено явно | `Actor::~Actor` пуст |
| `Transform` | Конструкторы `Component` | `Component` | Ручное удаление |
| `btRigidBody` | `RigidTransform` | `RigidTransform` и `BulletManager` | Повторное удаление |
| Material | `Mesh`, `MeshEntry` | `shared_ptr` | Управляется автоматически |
| Skeleton | Skeletal mesh | `shared_ptr` | Управляется автоматически |
| Shader program | `Shader::Link` | Статический кеш | Ошибочная очистка |
| VBO/EBO/VAO | `Mesh::InitBuffers` | `Mesh` | Явная очистка не обнаружена |
| UBO/SSBO | `BufferManager` | `BufferManager` | Явная очистка не обнаружена |
| Shadow FBO | Классы теней | Классы теней | Явная очистка не обнаружена |
| Texture ID | `Texture`, классы теней | Смешанное владение | Есть ручные функции удаления |

---

## 15. Критические технические проблемы

## P0 — ошибки корректности памяти и времени жизни

### P0.1. Повторное удаление `btRigidBody`

**Файлы:**

- [rigid_transform.cpp:26](../src/object/transform/rigid_transform.cpp#L26)
- [bullet.cpp:26](../src/managers/bullet.cpp#L26)

В `RigidTransform::~RigidTransform()` выполняются:

1. `BulletManager::RemoveRigidBody(rigidBody)`;
2. получение и удаление motion state через `rigidBody`;
3. удаление `rigidBody`.

При этом `BulletManager::RemoveRigidBody()` уже удаляет переданное физическое тело после удаления его из мира.

Фактическая последовательность:

```text
RigidTransform::~RigidTransform
    │
    ├── RemoveRigidBody
    │   ├── removeRigidBody
    │   └── delete body
    │
    ├── Обращение к уже удалённому body
    │
    └── Повторный delete body
```

Последствия при выполнении этого пути:

- use-after-free;
- double delete;
- неопределённое поведение;
- возможное повреждение памяти;
- аварийное завершение при уничтожении физического объекта.

Это наиболее однозначный дефект управления памятью в рассмотренном коде.

---

### P0.2. Невиртуальный деструктор Actor

**Файлы:**

- [actor.hpp:33](../include/entities/actor.hpp#L33)
- [scene.cpp:9](../src/scene/scene.cpp#L9)

`Actor` является полиморфным базовым классом и содержит виртуальные функции.

Его деструктор объявлен без `virtual`.

`Scene::~Scene()` выполняет удаление объектов через `Actor*`.

В контейнере находятся производные объекты, например `Ghost`, `TModel`, `StoneFloor`.

При выполнении такого удаления возникает неопределённое поведение C++.

В текущем основном пути сцена явно не уничтожается, поэтому дефект может оставаться скрытым.

Особенно важно исправлять его до введения полноценного автоматического уничтожения сцены.

---

### P0.3. Ошибочное уничтожение shader programs

**Файл:** [shader.cpp](../src/object/material/shader.cpp), `Shader::Delete`, `Shader::ClearСache`.

Перепутаны операции управления программами, shader objects и текстурами.

При использовании существующей очистки кеша возможны удаление посторонних ресурсов и сохранение ненужных программ.

Это необходимо устранить до реализации:

- перезагрузки шейдеров;
- смены сцен;
- очистки ресурсов;
- восстановления графического backend.

---

## P1 — высокий приоритет

### P1.1. Отсутствие полного жизненного цикла сцены

**Источники:** `main()`, `Window::Dispose`, `Scene::~Scene`, `Actor::~Actor`.

Сцена, акторы и компоненты создаются через `new`. Основной путь освобождения не завершён.

При реализации смены уровней это может стать источником накопления CPU-ресурсов и устаревших ссылок.

### P1.2. Отсутствие полного жизненного цикла GPU-ресурсов

**Источники:** `Mesh::InitBuffers`, `BufferManager::CreateBuffer`, конструкторы shadow map, `RenderManager::Dispose`.

Создаются VAO, буферы и framebuffer, но в рассмотренных классах нет соответствующей систематической очистки.

При уничтожении контекста драйвер освобождает связанные с ним ресурсы, однако это не решает задачу повторной загрузки, удаления объектов и смены сцен при продолжающейся работе приложения.

### P1.3. Расхождение требований OpenGL

**Источники:** `WindowManager::Initialize`, `Shader::RegisterUBOs`, `BufferManager::CreateBuffer`, GLSL 430.

Приложение может запускаться на текущем компьютере, но не иметь необходимых функций на другой конфигурации.

### P1.4. Ошибки обработки ресурсов

**Источники:** `Texture::Load`, `Shader::Compile`, `Shader::Link`, `AssimpMeshLoader::LoadMesh`.

Неудачная загрузка может оставлять объект в состоянии, которое допускает дальнейшее использование.

### P1.5. Неявные зависимости от глобального состояния

**Источники:** `BufferManager::Update`, `ComponentMesh::Render`, `Ghost::Ghost`, `Mesh::Mesh`.

Работоспособность ряда методов зависит от наличия полностью инициализированного окна, сцены, камеры, загрузчика и графических кешей.

Это увеличивает чувствительность системы к порядку создания и уничтожения объектов.

### P1.6. Постоянная генерация неиспользуемых точечных теней

**Источники:** `SceneLighting::Initialize`, `SceneShadow::ShadowPass`.

Шесть дополнительных проходов выполняются при нулевом количестве активных точечных источников.

---

## P2 — средний приоритет

| Проблема | Последствие | Источник |
|---|---|---|
| Повторный пересчёт transform tree | Дополнительная нагрузка CPU | `Actor::Render`, `Actor::RenderShadowPass` |
| Повторные привязки материалов | Дополнительные графические команды | `Mesh::Bind`, `ComponentMesh::Render` |
| Обязательное изменение размера текстур | Дополнительная память и CPU-работа | `Texture::Load` |
| Отсутствие проверки FBO | Позднее обнаружение ошибок | Конструкторы shadow map |
| Жёсткие пути ресурсов | Ограниченная переносимость | `TModel::Initialize` |
| Жёсткие пути CMake | Зависимость от build-директории | Корневой `CMakeLists.txt` |
| Сохранение depth cubemap при первом проходе | Возможная задержка первого кадра | `ShadowPointLight::ShadowPass` |
| Изменение размера `vbos` и последующий `push_back` | Лишние записи метаданных | `Mesh::InitBuffers`, `Mesh::AddAttribute` |
| Камера обновляется до движения | Возможное рассогласование состояния | `Scene::Callback` |
| Связь материала с ImGui | Усложнение повторного использования | `Material::UniformUIController` |
| Фиксированная область направленных теней | Ограниченное покрытие сцены | `ShadowDirectionalLight::ShadowPass` |

---

## 16. Потокобезопасность

В рассмотренном основном пути движок организован вокруг последовательного выполнения:

- обновления времени;
- обновления сцены;
- рендеринга;
- UI;
- обработки событий.

В собственном коде `src` при проведённом поиске не обнаружено явного использования `std::thread` или `std::async`.

Это не позволяет утверждать, что внутренние реализации внешних библиотек полностью однопоточные.

## Потенциальные ограничения при добавлении многопоточности

| Область | Причина |
|---|---|
| `Shader::cache` | Общий изменяемый контейнер |
| `Texture::cache` | Общий изменяемый контейнер |
| `Mesh::cache` | Общий изменяемый контейнер |
| `GlobalState` | Глобальные изменяемые данные |
| `WindowManager::curWindow` | Глобальный текущий контекст |
| `BufferManager` | Разделяемые GPU-буферы |
| `AssimpMeshLoader::InitMaterials` | Создание GPU-текстур внутри загрузчика |
| `ComponentMesh::Render` | Изменение параметров общего материала |

**Источники:** `Shader::Create`, `Texture::Create`, `Mesh::Create`, `GlobalState`, `BufferManager::Update`, `AssimpMeshLoader::InitMaterials`, `ComponentMesh::Render`.

В настоящее время наличие фактической гонки данных по этим участкам не установлено.

При будущем добавлении фоновой загрузки необходима граница между:

1. Чтением и декодированием данных на CPU.
2. Созданием и обновлением GPU-ресурсов.
3. Публикацией готового ресурса в кеше.

---

## 17. Готовность к переходу на Vulkan

### 17.1. Общая оценка

Переход на Vulkan возможен без переписывания игровой и компонентной части движка.

Главное препятствие состоит в распределении непосредственных OpenGL-вызовов по большому числу классов, которые одновременно выполняют логические задачи движка.

Сейчас один и тот же код зачастую:

- хранит данные;
- определяет порядок рендеринга;
- управляет графическим состоянием;
- выполняет конкретную OpenGL-команду.

Для Vulkan эти обязанности потребуется постепенно разделить.

---

### 17.2. Карта прямых зависимостей от OpenGL

| Класс | Зависимость | Источник |
|---|---|---|
| `WindowManager` | Создание OpenGL-контекста | `window_manager.cpp` |
| `Window` | Framebuffer, viewport, swap, clear | `window.cpp` |
| `RenderManager` | GLEW, depth state | `render.cpp` |
| `BufferManager` | UBO, SSBO, buffer objects | `buffer.cpp` |
| `Shader` | Компиляция, линковка, reflection | `shader.cpp` |
| `Texture` | Создание и загрузка текстур | `texture.cpp` |
| `TextureUnit` | Привязка texture units | `texture_unit.cpp` |
| `Material` | `glUniform`, привязка текстур | `material.cpp` |
| `Mesh` | VAO, VBO, EBO | `mesh.cpp` |
| `MeshData::MeshEntry` | Индексная отрисовка | `mesh_data.cpp` |
| `ComponentMesh` | Uniform-команды теней | `component/template/mesh.cpp` |
| `Scene` | Depth state и culling skybox | `scene.cpp` |
| `ShadowPointLight` | Cubemap и framebuffer | `shadow_point_light.cpp` |
| `ShadowDirectionalLight` | Depth texture и framebuffer | `shadow_directional_light.cpp` |
| `ImGuiManager` | ImGui OpenGL backend | `imgui.cpp` |

Объём зависимостей показывает, что замены одного `RenderManager` будет недостаточно для поддержки второго API.

---

### 17.3. Какие части движка можно сохранить

| Подсистема | Возможность сохранения | Необходимые изменения |
|---|---|---|
| Actor | Высокая | Отделить передачу объектов в рендеринг |
| Component tree | Высокая | Разделить обновление и графические команды |
| Transform | Высокая | Проверить соглашения координат |
| Camera | Высокая | Адаптировать соглашения проекции |
| Bullet Physics | Высокая | Исправить жизненный цикл |
| TimeManager | Высокая | Существенных изменений для backend не требуется |
| Ассеты моделей | Высокая | Сохранить форматы и CPU-данные |
| Assimp loader | Высокая | Отделить создание GPU-текстур |
| MeshData | Высокая | Вынести графическую команду `Draw` |
| Skeleton | Высокая | Сохранить CPU-расчёты |
| Animator | Высокая | Сохранить вычисление анимации |
| SceneLighting | Высокая | Формализовать размещение данных GPU |
| Material values | Высокая | Отделить backend-зависимую привязку |
| Shadow calculations | Высокая | Отделить математику от framebuffer |
| Shader source | Частичная | Адаптировать интерфейсы GLSL и компиляцию |
| BufferManager | Частичная | Сохранить назначения буферов |
| Mesh GPU representation | Низкая | Нужна реализация для Vulkan |
| Shader backend | Низкая | Нужна реализация Vulkan pipeline |
| Texture backend | Низкая | Нужна реализация изображений и памяти Vulkan |

Основанием для высокой оценки сохранности служит наличие самостоятельных CPU-структур в `MeshData`, `Transform`, `SceneLighting`, классах анимации и логике компонентов.

Оценка относится к возможности повторного использования логики. Она не означает, что все перечисленные файлы уже компилируются без зависимостей от OpenGL.

---

### 17.4. Главная архитектурная проблема

Текущая последовательность:

```text
Scene
    ↓
Actor
    ↓
ComponentMesh
    ↓
Mesh
    ↓
Material
    ↓
OpenGL
```

В нескольких местах цепочки присутствуют прямые вызовы OpenGL.

Для поддержки двух backend целевое разделение может выглядеть следующим образом:

```mermaid
flowchart TD
    A["Scene / Actor / Component"]
    B["Данные видимых объектов"]
    C["Renderer"]
    D["Описание проходов"]
    E["Graphics backend"]

    F["OpenGL backend"]
    G["Vulkan backend"]

    H["OpenGL Driver"]
    I["Vulkan Driver"]

    A --> B
    B --> C
    C --> D
    D --> E

    E --> F
    E --> G

    F --> H
    G --> I
```

Это предлагаемая архитектура дальнейшего развития. В текущем проекте такой границы ещё нет.

---

## 18. Минимальный набор графических абстракций

Для проекта достаточно начать с нескольких конкретных областей ответственности.

Создавать универсальную систему, повторяющую все функции Vulkan и OpenGL, на текущем этапе не требуется.

### 18.1. Graphics device

**Текущая основа:** `RenderManager`.

Ответственность:

- инициализация графического API;
- получение возможностей устройства;
- создание графических ресурсов;
- управление временем жизни устройства;
- начало и завершение кадра.

В OpenGL-реализации сюда постепенно может перейти существующий код инициализации GLEW и графического состояния.

---

### 18.2. GPU buffer

**Текущая основа:** `BufferManager`, `BufferInfo`, `BufferType`.

Независимые свойства:

- размер;
- назначение;
- частота обновления;
- формат данных;
- логический идентификатор.

OpenGL-реализация продолжит использовать текущие buffer objects.

Vulkan-реализация сможет самостоятельно определять выделение памяти, способ загрузки и синхронизацию.

---

### 18.3. Geometry

**Текущая основа:** `MeshData`, `MeshEntry`, `Mesh`.

В качестве независимого описания геометрии можно сохранить:

- форматы атрибутов;
- массивы вершин;
- индексы;
- `BaseVertex`;
- `BaseIndex`;
- `NumIndices`;
- разбиение на части.

VAO должен остаться деталью OpenGL-реализации.

---

### 18.4. Texture и sampler

**Текущая основа:** `Texture`, `TextureUnit`.

Потребуется разделить понятия:

- декодированного изображения;
- графического изображения;
- параметров семплирования;
- назначения текстуры в материале;
- владения GPU-ресурсом.

Особенно полезно это будет для depth textures, которые сейчас создаются классами теней и затем помещаются в общий кеш текстур.

---

### 18.5. Shader и pipeline

**Текущая основа:** `Shader`, `Shader::RegisterAttributes`, `Shader::RegisterUniforms`, `Shader::RegisterUBOs`.

Существующую информацию о параметрах можно сохранить на логическом уровне.

При дальнейшем развитии понадобятся описания:

- shader stages;
- vertex layout;
- depth state;
- culling;
- blending;
- форматов render targets;
- ресурсов шейдера.

Сейчас эти свойства распределены между `Shader`, `Mesh`, `Scene::DrawSkybox` и `RenderManager::Initialize`.

Для Vulkan объединение состояния в описание графического pipeline является существенной частью реализации.

---

### 18.6. Render target

**Текущая основа:**

- `Window::BindFrameBuffer`;
- `ShadowPointLight`;
- `ShadowDirectionalLight`.

Представление render target должно описывать:

- размеры;
- цветовые attachments;
- depth attachment;
- правила очистки;
- назначение результата.

Это позволит описывать основное окно и карты теней через общий механизм, сохраняя различную реализацию внутри графических backend.

---

### 18.7. Render queue

Это наиболее полезное архитектурное дополнение для текущего проекта.

Сейчас `ComponentMesh::Render()` сразу отправляет графические команды.

В дальнейшем компонент может предоставлять описание объекта для отрисовки.

Логически одна запись очереди должна содержать:

| Данные | Текущий источник |
|---|---|
| Геометрия | `Mesh` |
| Индексный диапазон | `MeshEntry` |
| Материал | `Material` |
| Матрица модели | `ComponentMesh::GetMatrix` |
| Параметры анимации | Skeletal-компоненты |
| Участие в тенях | `castsShadow` |
| Назначение прохода | `ShadowMapType` и основной проход |

Это позволит:

- отделить объекты сцены от API;
- повторно использовать подготовленные данные в нескольких проходах;
- сортировать команды по материалам;
- уменьшить повторные изменения состояния;
- добавить отсечение невидимых объектов;
- подготовить данные для Vulkan command buffers.

---

## 19. Сопоставление OpenGL и будущей реализации Vulkan

Следующая таблица показывает концептуальное соответствие существующих элементов движка будущему Vulkan backend. Это план миграции, а не описание уже реализованных возможностей.

| Текущая реализация | Возможное представление в Vulkan |
|---|---|
| GLFW OpenGL context | GLFW window и Vulkan surface |
| `glfwSwapBuffers` | Swapchain presentation |
| `GLuint` VBO | Vertex buffer с выделенной памятью |
| `GLuint` EBO | Index buffer |
| VAO | Vertex input description и привязка буферов |
| `glUseProgram` | Graphics pipeline |
| `glUniform` | Данные буферов или push constants |
| Texture units | Descriptor bindings |
| `GL_UNIFORM_BUFFER` | Uniform buffer |
| `GL_SHADER_STORAGE_BUFFER` | Storage buffer |
| `glTexImage2D` | Image и загрузка данных |
| Depth cubemap | Cube-compatible depth image |
| FBO | Rendering attachments |
| `glDrawElementsBaseVertex` | Indexed draw command |
| `glViewport` | Dynamic viewport или состояние pipeline |
| `glDepthFunc` | Depth-stencil state |
| `glCullFace` | Rasterization state |
| Автоматическое управление состоянием OpenGL | Явная синхронизация и управление состояниями ресурсов |

### Что придётся реализовать дополнительно

В текущем OpenGL-коде отсутствуют самостоятельные подсистемы для следующих задач Vulkan:

- выбор физического устройства;
- создание логического устройства;
- очереди команд;
- управление swapchain;
- управление памятью GPU;
- command pools;
- command buffers;
- descriptor sets;
- создание pipeline;
- синхронизация кадров;
- управление переходами состояний изображений;
- отложенное освобождение ресурсов, используемых GPU.

Их необходимо рассматривать как обязанности будущего Vulkan backend. Игровые классы не должны получать зависимости от этих механизмов.

---

## 20. Приоритеты дальнейшей разработки

## Этап 1. Корректность C++ и владение ресурсами

**Приоритет: максимальный.**

| № | Задача | Затрагиваемые классы |
|---|---|---|
| 1 | Устранить повторное удаление физических тел | `RigidTransform`, `BulletManager` |
| 2 | Обеспечить корректное полиморфное уничтожение | `Actor` |
| 3 | Определить владельца сцены | `Window`, `Scene`, `main` |
| 4 | Определить владельца компонентов | `Actor`, `Component` |
| 5 | Организовать уничтожение skybox | `Scene` |
| 6 | Исправить удаление программ шейдеров | `Shader` |
| 7 | Описать владение текстурами карт глубины | `Texture`, shadow map classes |
| 8 | Завершить освобождение GPU-буферов и FBO | `Mesh`, `BufferManager`, `SceneShadow` |

Рекомендуемый порядок завершения подсистем после устранения ошибок владения:

```text
Остановка основного цикла
    ↓
Завершение UI
    ↓
Уничтожение объектов сцены
    ↓
Освобождение связанных физических тел
    ↓
Освобождение графических ресурсов
    ↓
Завершение графической подсистемы
    ↓
Уничтожение физического мира
    ↓
Уничтожение окон и контекста
```

Ключевые ограничения:

- физические тела должны освобождаться при существующем Bullet world;
- OpenGL-ресурсы должны освобождаться при существующем подходящем контексте.

**Критерий завершения этапа:** приложение способно корректно создать и уничтожить сцену несколько раз в рамках одного процесса.

---

## Этап 2. Надёжность загрузки и сборки

| № | Задача | Источник проблемы |
|---|---|---|
| 1 | Зафиксировать реальные требования к OpenGL | `WindowManager::Initialize` |
| 2 | Проверять графические возможности при запуске | `RenderManager::Initialize` |
| 3 | Определить общую корневую директорию ресурсов | `TModel`, `Texture`, `Shader` |
| 4 | Исправить контракт результата импорта | `AssimpMeshLoader::LoadMesh` |
| 5 | Обрабатывать неудачную загрузку текстур | `Texture::Load` |
| 6 | Обрабатывать неудачную компиляцию и линковку | `Shader` |
| 7 | Проверять создание framebuffer | Классы теней |
| 8 | Разделить конфигурации библиотек Debug и Release | CMake |
| 9 | Устранить зависимость от фиксированного `build/_deps` | Корневой CMake |

**Критерий завершения этапа:** проект запускается из контролируемой рабочей директории, а отсутствие отдельного ресурса приводит к понятной диагностике.

---

## Этап 3. Стабилизация существующего OpenGL renderer

| № | Задача | Ожидаемый результат |
|---|---|---|
| 1 | Выполнять теневые проходы только для активных источников | Исключение ненужных обходов |
| 2 | Разделить Update и Render | Согласованное состояние кадра |
| 3 | Вычислять мировые матрицы один раз за обновление | Снижение повторной CPU-работы |
| 4 | Устранить повторные привязки материала | Снижение количества GL-команд |
| 5 | Отделить сохранение карт глубины | Исключение отладочного чтения GPU из штатного кадра |
| 6 | Добавить статистику draw calls | Измеримость производительности |
| 7 | Добавить измерения времени проходов | Выявление реальных узких мест |
| 8 | Проверить параметры точечного освещения | Независимое управление источниками |
| 9 | Проверить skeletal shadow passes | Согласованность геометрии и теней |

**Критерий завершения этапа:** стоимость каждого графического прохода измеряется, а число проходов определяется активной сценой.

---

## Этап 4. Выделение независимого renderer

Рекомендуемый порядок:

1. Отделить `MeshEntry::Draw()` от структуры CPU-данных.
2. Вынести OpenGL-команды из `ComponentMesh`.
3. Разделить параметры материала и их GPU-привязку.
4. Выделить независимые описания геометрии.
5. Передавать данные камеры и света в renderer явно.
6. Выделить очередь объектов для отрисовки.
7. Перенести координацию проходов из `Scene::Callback()` в renderer.
8. Сохранить OpenGL как первую реализацию этой архитектуры.

**Критерий завершения этапа:** основная сцена, акторы и компоненты формируют данные кадра без непосредственной отправки OpenGL-команд.

На этом этапе текущий движок должен продолжать отображать существующую демонстрационную сцену.

---

## Этап 5. Минимальный Vulkan backend

После появления независимой границы renderer можно начать экспериментальную реализацию Vulkan.

Первая контрольная сцена должна содержать минимум функциональности:

- окно;
- очистку изображения;
- один индексный меш;
- один материал;
- одну текстуру;
- матрицы модели, вида и проекции;
- depth testing.

Использовать существующие CPU-данные геометрии и модели.

**Критерий завершения этапа:** один и тот же игровой объект может отображаться через OpenGL и Vulkan без изменения его класса.

---

## Этап 6. Функциональное выравнивание backend

После получения минимально работающего Vulkan renderer переносить существующие возможности последовательно.

| Порядок | Функциональность |
|---:|---|
| 1 | Статические модели Assimp |
| 2 | Несколько материалов модели |
| 3 | Камера и общие буферы |
| 4 | Направленное освещение |
| 5 | PBR-материалы |
| 6 | Skybox |
| 7 | Directional shadow map |
| 8 | Point shadow cubemap |
| 9 | Скелетная анимация |
| 10 | Dual quaternion skinning |
| 11 | ImGui |
| 12 | Оптимизация и профилирование |

OpenGL при этом можно сохранить как рабочий backend и средство сравнения результатов.

---

## 21. Итоговая дорожная карта

```mermaid
flowchart TD
    A["Текущий Engine<br/>Работающий OpenGL renderer"]

    B["1. Владение и RAII<br/>Scene, Actor, Component, Bullet, GPU"]
    C["2. Надёжность<br/>Ресурсы, диагностика, CMake"]
    D["3. Оптимизация OpenGL<br/>Transforms, shadows, materials"]
    E["4. Независимый Renderer<br/>Render queue и описание ресурсов"]

    F["OpenGL backend"]
    G["5. Минимальный Vulkan backend"]

    H["6. Единая функциональность<br/>Материалы, свет, тени, анимация"]

    I["7. Измерение производительности<br/>Дальнейшее развитие движка"]

    A --> B --> C --> D --> E
    E --> F
    E --> G
    F --> H
    G --> H
    H --> I
```

## Рекомендуемый порядок приоритетов

| Направление | Приоритет | Сложность |
|---|---|---|
| Исправление ошибок времени жизни | P0 | Средняя |
| Владение сценой и компонентами | P0 | Средняя |
| Корректная очистка GPU | P0 | Средняя |
| Проверка версии OpenGL | P1 | Низкая |
| Надёжная загрузка ресурсов | P1 | Средняя |
| Воспроизводимая сборка | P1 | Средняя |
| Устранение лишних теневых проходов | P1 | Низкая |
| Разделение Update и Render | P1 | Средняя |
| Профилирование | P2 | Средняя |
| Render queue | P2 | Средняя |
| Абстракция графических ресурсов | P2 | Высокая |
| Vulkan backend | P3 | Высокая |
| Полное функциональное выравнивание | P3 | Высокая |

Приоритеты отражают рекомендуемую последовательность инженерных работ с учётом зависимостей между ними.

---

## 22. Заключение

У Engine уже сформирована существенная функциональная база собственного 3D-движка:

- компонентная модель игровых объектов;
- иерархические преобразования;
- импорт геометрии;
- управление материалами;
- автоматическое обнаружение параметров шейдеров;
- собственная система общих GPU-буферов;
- forward rendering с PBR-элементами;
- двумерные и кубические карты теней;
- матричная и dual quaternion скелетная анимация;
- интеграция физики;
- отладочный интерфейс.

**Я бы сохранил существующую архитектуру Actor–Component и продолжил развивать её.** В изученном коде нет оснований считать, что для дальнейшего развития необходим полный переход на ECS, переписывание математической библиотеки или замена системы игровых объектов.

Наиболее полезным следующим архитектурным результатом станет такое состояние движка, при котором:

- `Scene` определяет содержимое мира;
- `Actor` и `Component` определяют поведение объектов;
- `MeshData` определяет геометрию;
- `Material` определяет свойства поверхности;
- `Renderer` определяет порядок отрисовки;
- графический backend выполняет команды конкретного API.

Ключевое преимущество этого пути заключается в возможности постепенно развивать движок, сохраняя его работоспособность после каждого этапа.

**Моя основная рекомендация — сначала завершить управление временем жизни ресурсов, затем выделить renderer на базе уже работающего OpenGL и только после этого подключать Vulkan.** Это позволит использовать текущую реализацию как проверенную функциональную основу и избежать одновременной отладки архитектуры движка и нового графического API.
