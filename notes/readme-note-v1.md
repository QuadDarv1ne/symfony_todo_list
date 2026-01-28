# 📋 Приложение Todo List на Symfony

**Это простое, но полноценное приложение Todo List, построенное на Symfony, демонстрирующее современные практики веб-разработки, включая:**

- Архитектура `MVC`
- `Doctrine ORM` для управления базой данных
- Компонент форм `Symfony`
- `Bootstrap 5` для фронтенда
- Защита `CSRF`
- Шаблонизация `Twig`

## 🛠️ Этапы разработки

### 📦 Шаг №1: Создание сущности Task

**Сущность Task** — центральная модель нашего приложения.

**Создадим её с помощью консольной команды `Symfony`:**

```bash
# Выполните в терминале PhpStorm
php bin/console make:entity Task
```

**Конфигурация полей:**

- `name` (string, 255) - краткое название задачи
- `description` (text, nullable) - подробное описание
- `isDone` (boolean) - статус выполнения (по умолчанию false)
- `createdAt` (datetime) - дата создания (автоматически `new DateTimeImmutable()`)
- `updatedAt` (datetime) - дата обновления (автоматически обновляется)

**Генерация и выполнение миграции:**

```bash
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

### Шаг №2: Создание контроллера и методов CRUD

**Теперь создадим контроллер с базовыми операциями `CRUD` (Список, Создание, Обновление, Удаление):**

```bash
php bin/console make:controller TaskController
```

Откройте `src/Controller/TaskController.php` и замените содержимое на:

```php
<?php
// src/Controller/TaskController.php

namespace App\Controller;

use App\Entity\Task;
use App\Form\TaskType;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

#[Route('/task')]
class TaskController extends AbstractController
{
    #[Route('/', name: 'app_task_index', methods: ['GET'])]
    public function index(EntityManagerInterface $entityManager): Response
    {
        // Получаем все задачи, отсортированные по дате создания (новые сверху)
        $tasks = $entityManager
            ->getRepository(Task::class)
            ->findBy([], ['createdAt' => 'DESC']);

        return $this->render('task/index.html.twig', [
            'tasks' => $tasks,
        ]);
    }

    #[Route('/new', name: 'app_task_new', methods: ['GET', 'POST'])]
    public function new(Request $request, EntityManagerInterface $entityManager): Response
    {
        $task = new Task();
        $form = $this->createForm(TaskType::class, $task);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $entityManager->persist($task);
            $entityManager->flush();

            $this->addFlash('success', 'Задача успешно создана!');
            return $this->redirectToRoute('app_task_index');
        }

        return $this->render('task/new.html.twig', [
            'task' => $task,
            'form' => $form,
        ]);
    }

    #[Route('/{id}', name: 'app_task_show', methods: ['GET'])]
    public function show(Task $task): Response
    {
        return $this->render('task/show.html.twig', [
            'task' => $task,
        ]);
    }

    #[Route('/{id}/edit', name: 'app_task_edit', methods: ['GET', 'POST'])]
    public function edit(Request $request, Task $task, EntityManagerInterface $entityManager): Response
    {
        $form = $this->createForm(TaskType::class, $task);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $task->setUpdatedAt(new \DateTimeImmutable());
            $entityManager->flush();

            $this->addFlash('success', 'Задача обновлена!');
            return $this->redirectToRoute('app_task_index');
        }

        return $this->render('task/edit.html.twig', [
            'task' => $task,
            'form' => $form,
        ]);
    }

    #[Route('/{id}', name: 'app_task_delete', methods: ['POST'])]
    public function delete(Request $request, Task $task, EntityManagerInterface $entityManager): Response
    {
        if ($this->isCsrfTokenValid('delete'.$task->getId(), $request->request->get('_token'))) {
            $entityManager->remove($task);
            $entityManager->flush();
            $this->addFlash('success', 'Задача удалена!');
        }

        return $this->redirectToRoute('app_task_index');
    }
    
    #[Route('/{id}/toggle', name: 'app_task_toggle', methods: ['POST'])]
    public function toggle(Task $task, EntityManagerInterface $entityManager): Response
    {
        // Меняем статус задачи на противоположный
        $task->setIsDone(!$task->isIsDone());
        $task->setUpdatedAt(new \DateTimeImmutable());
        $entityManager->flush();
        
        $this->addFlash('success', 'Статус задачи обновлен!');
        return $this->redirectToRoute('app_task_index');
    }
}
```
### 📝 Шаг №3: Генерация формы TaskType

Symfony сгенерирует форму на основе полей сущности:

```bash
php bin/console make:form TaskType Task
```

Откройте `src/Form/TaskType.php` и настройте поля:

```php
public function buildForm(FormBuilderInterface $builder, array $options): void
{
    $builder
        ->add('name', TextType::class, [
            'label' => 'Название',
            'attr' => ['class' => 'form-control']
        ])
        ->add('description', TextareaType::class, [
            'label' => 'Описание',
            'required' => false,
            'attr' => ['class' => 'form-control', 'rows' => 5]
        ])
        // Поле isDone не добавляем — оно будет меняться отдельной кнопкой
    ;
}
```
### 🎨 Шаг №4: Создание шаблонов Twig

Создайте папку `templates/task` и добавьте базовые шаблоны.

#### 1. Основной шаблон списка задач (`templates/task/index.html.twig`):

```twig
{% extends 'base.html.twig' %}

{% block title %}Список задач{% endblock %}

{% block body %}
<div class="container mt-4">
    <h1 class="mb-4">Мой To-Do List</h1>
    
    <a href="{{ path('app_task_new') }}" class="btn btn-primary mb-3">
        <i class="bi bi-plus-circle"></i> Создать новую задачу
    </a>
    
    {% for message in app.flashes('success') %}
        <div class="alert alert-success alert-dismissible fade show">
            {{ message }}
            <button type="button" class="btn-close" data-bs-dismiss="alert"></button>
        </div>
    {% endfor %}
    
    <div class="list-group">
        {% for task in tasks %}
        <div class="list-group-item d-flex justify-content-between align-items-center">
            <div>
                <div class="form-check">
                    <form action="{{ path('app_task_toggle', {'id': task.id}) }}" method="post" class="d-inline">
                        <input type="hidden" name="_token" value="{{ csrf_token('toggle' ~ task.id) }}">
                        <input class="form-check-input me-2" type="checkbox" 
                               onchange="this.form.submit()" {{ task.isDone ? 'checked' : '' }}>
                        <label class="form-check-label {{ task.isDone ? 'text-decoration-line-through text-muted' : '' }}">
                            <strong>{{ task.name }}</strong>
                            <small class="text-muted ms-2">{{ task.createdAt|date('d.m.Y H:i') }}</small>
                        </label>
                    </form>
                </div>
                {% if task.description %}
                    <p class="mb-0 ms-4 mt-1">{{ task.description }}</p>
                {% endif %}
            </div>
            <div class="btn-group btn-group-sm">
                <a href="{{ path('app_task_show', {'id': task.id}) }}" class="btn btn-outline-info">
                    <i class="bi bi-eye"></i>
                </a>
                <a href="{{ path('app_task_edit', {'id': task.id}) }}" class="btn btn-outline-warning">
                    <i class="bi bi-pencil"></i>
                </a>
                <form action="{{ path('app_task_delete', {'id': task.id}) }}" method="post" class="d-inline">
                    <input type="hidden" name="_token" value="{{ csrf_token('delete' ~ task.id) }}">
                    <button type="submit" class="btn btn-outline-danger" 
                            onclick="return confirm('Удалить задачу?')">
                        <i class="bi bi-trash"></i>
                    </button>
                </form>
            </div>
        </div>
        {% else %}
            <div class="alert alert-info">Задачи не найдены. Создайте первую!</div>
        {% endfor %}
    </div>
</div>
{% endblock %}
```

#### 2. Шаблон формы (`templates/task/_form.html.twig`) для повторного использования в создании и редактировании:

```twig
{{ form_start(form) }}
    {{ form_row(form.name) }}
    {{ form_row(form.description) }}
    
    <button class="btn btn-success">{{ button_label|default('Сохранить') }}</button>
    <a href="{{ path('app_task_index') }}" class="btn btn-secondary">Назад к списку</a>
{{ form_end(form) }}
```

#### 3. Простые шаблоны для new.html.twig и edit.html.twig:

```twig
{# templates/task/new.html.twig #}
{% extends 'base.html.twig' %}
{% block title %}Новая задача{% endblock %}
{% block body %}
    <h1>Создание новой задачи</h1>
    {{ include('task/_form.html.twig') }}
{% endblock %}
```

### 🧪 Шаг №5: Запуск и тестирование

Запустите встроенный сервер Symfony, если он еще не запущен:

```bash
symfony server:start
```

Откройте браузер и перейдите по адресу: `http://localhost:8000/task`

Создайте, отредактируйте, отметьте выполненными и удалите несколько задач, чтобы проверить функциональность.

## Реализованные функции

- ✅ Создание новых задач
- ✅ Просмотр списка задач с датой создания
- ✅ Редактирование существующих задач
- ✅ Удаление задач с подтверждением
- ✅ Переключение статуса выполнения задач
- ✅ Всплывающие сообщения для обратной связи
- ✅ Защита CSRF
- ✅ Адаптивный интерфейс Bootstrap 5
- ✅ Автоматическое обновление временных меток

