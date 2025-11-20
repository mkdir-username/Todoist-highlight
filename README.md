# Todoist-highlight

<img width="1424" height="930" alt="image" src="https://github.com/user-attachments/assets/cf3c4014-b474-41f2-8e84-b71c957d7ed4" />

```js
// ==UserScript==
// @name         Todoist - Автозамена $date и $left (МСК) + Цветная маркировка задач
// @namespace    http://tampermonkey.net/
// @version      4.0
// @description  Заменяет $date на текущую дату и $left на рабочие дни до конца квартала + окрашивает задачи по типам
// @author       mkdir_username
// @match        https://app.todoist.com/app/project/*
// @icon         https://app.todoist.com/favicon.ico
// @grant        none
// @run-at       document-idle
// ==/UserScript==

(function() {
    'use strict';

    // ============ КОНФИГУРАЦИЯ ЦВЕТОВ ============
    const TASK_COLORS = {
        // --- РАБОЧИЕ ЗАДАЧИ ---

        // DEV: Синий (Классика для "В работе" / Jira In Progress)
        'DEV': {
            background: 'rgba(59, 130, 246, 0.08)',
            border: '#3b82f6',
            label: '#3b82f6'
        },
        // TECH: Фиолетовый (Глубокий цвет для "внутренностей", архитектуры)
        'TECH': {
            background: 'rgba(147, 51, 234, 0.08)',
            border: '#9333ea',
            label: '#9333ea'
        },
        // FIX: Красный (Ошибка, проблема, баг)
        'FIX': {
            background: 'rgba(239, 68, 68, 0.08)',
            border: '#ef4444',
            label: '#ef4444'
        },
        // SPIKE: Голубой/Cyan (Исследование, "Blue sky thinking", отличается от DEV и TEST)
        // БЫЛО: Зеленый (конфликтовал со смыслом "Done")
        'SPIKE': {
            background: 'rgba(6, 182, 212, 0.08)',
            border: '#06b6d4',
            label: '#06b6d4'
        },

        // --- ЛИЧНЫЕ ЗАДАЧИ ---

        // DO: Желтый (Внимание, "Сделать", стикеры)
        'DO': {
            background: 'rgba(234, 179, 8, 0.08)',
            border: '#eab308',
            label: '#eab308'
        },
        // BUY: Оранжевый/Золотой (Ваш выбор. Финансы, золото)
        'BUY': {
            background: 'rgba(255, 165, 0, 0.08)',
            border: '#FFA500',
            label: '#FFA500'
        },
        // READ: Бирюзовый/Teal (Спокойный цвет для чтения)
        'READ': {
            background: 'rgba(20, 184, 166, 0.08)',
            border: '#14b8a6',
            label: '#14b8a6'
        },
        // WRITE: Индиго (Отличается от READ. Цвет творчества/чернил)
        // БЫЛО: Бирюзовый (дубликат)
        'WRITE': {
            background: 'rgba(99, 102, 241, 0.08)',
            border: '#6366f1',
            label: '#6366f1'
        },

        // --- ДОПОЛНИТЕЛЬНЫЕ ТИПЫ ---

        // MEET: Розовый (Социальное, люди. Хорошо виден в календаре, отличается от TECH)
        // БЫЛО: Фиолетовый (конфликт с TECH)
        'MEET': {
            background: 'rgba(244, 63, 94, 0.08)',
            border: '#f43f5e',
            label: '#f43f5e'
        },
        // REVIEW: Фуксия/Маджента (Критический взгляд, "Code Review". Отличается от BUY)
        // БЫЛО: Оранжевый (конфликт с BUY)
        'REVIEW': {
            background: 'rgba(217, 70, 239, 0.08)',
            border: '#d946ef',
            label: '#d946ef'
        },
        // DEPLOY: Бордовый/Темно-красный (Опасно, продакшн)
        'DEPLOY': {
            background: 'rgba(153, 27, 27, 0.08)',
            border: '#991b1b',
            label: '#991b1b'
        },
        // TEST: Лаймовый/Зеленый (Ассоциация: "Tests Passed", "Green Build")
        // БЫЛО: Голубой (конфликт с DEV)
        'TEST': {
            background: 'rgba(34, 197, 94, 0.08)',
            border: '#22c55e',
            label: '#22c55e'
        },
        // DOC: Серый/Slate (Нейтральный, "бумага")
        'DOC': {
            background: 'rgba(100, 116, 139, 0.08)',
            border: '#64748b',
            label: '#64748b'
        },
        // REFACTOR: Сине-серый (Структурное изменение, холодно и технично)
        // БЫЛО: Индиго (теперь занят WRITE, да и был близок к TECH)
        'REFACTOR': {
            background: 'rgba(71, 85, 105, 0.08)',
            border: '#475569',
            label: '#475569'
        }
    };


    // ============ ВНЕДРЕНИЕ СТИЛЕЙ ============
    function injectStyles() {
        const styleId = 'todoist-task-colors';

        // Удаляем старые стили если есть
        const existingStyle = document.getElementById(styleId);
        if (existingStyle) {
            existingStyle.remove();
        }

        const style = document.createElement('style');
        style.id = styleId;

        let css = `
            /* Базовые стили для окрашенных задач */
            .task-colored {
                transition: all 0.2s ease;
            }

            .task-colored:hover {
                transform: translateY(-1px);
                box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            }
        `;

        // Генерируем CSS для каждого типа задач
        Object.entries(TASK_COLORS).forEach(([type, colors]) => {
            css += `
                .task-type-${type.toLowerCase()} {
                    background: ${colors.background} !important;
                    border-left: 3px solid ${colors.border} !important;
                    border-radius: 6px !important;
                }

                .task-type-${type.toLowerCase()} .task_content strong,
                .task-type-${type.toLowerCase()} .task_content b {
                    color: ${colors.label} !important;
                    font-weight: 700 !important;
                }
            `;
        });

        // Специальные стили для неприоритетной колонки QUEUE_HUYE
        css += `
            /* Неприоритетные задачи в QUEUE_HUYE */
            .task-low-priority {
                background: rgba(156, 163, 175, 0.05) !important;
                border-left: 2px solid #d1d5db !important;
                opacity: 0.6 !important;
                border-radius: 6px !important;
            }

            .task-low-priority:hover {
                opacity: 0.8 !important;
            }

            .task-low-priority .task_content {
                color: #6b7280 !important;
            }

            .task-low-priority strong,
            .task-low-priority b {
                color: #9ca3af !important;
            }
        `;

        style.textContent = css;
        document.head.appendChild(style);
    }

    // ============ ФУНКЦИИ РАБОТЫ С ДАТОЙ ============
    function getMoscowDate() {
        const now = new Date();
        const moscowTime = new Date(now.toLocaleString('en-US', { timeZone: 'Europe/Moscow' }));
        const day = String(moscowTime.getDate()).padStart(2, '0');
        return `${day}`;
    }

    function generateRussianHolidays(year) {
        const holidays = new Set();

        // Новогодние каникулы (1-8 января)
        for (let day = 1; day <= 8; day++) {
            holidays.add(new Date(year, 0, day).toISOString().split('T')[0]);
        }

        // Основные праздники (фиксированные даты)
        const fixedHolidays = [
            { month: 1, day: 23 },  // День защитника Отечества (23 февраля)
            { month: 2, day: 8 },   // Международный женский день (8 марта)
            { month: 4, day: 1 },   // Праздник Весны и Труда (1 мая)
            { month: 4, day: 9 },   // День Победы (9 мая)
            { month: 5, day: 12 },  // День России (12 июня)
            { month: 10, day: 4 },  // День народного единства (4 ноября)
        ];

        fixedHolidays.forEach(holiday => {
            const date = new Date(year, holiday.month, holiday.day);
            holidays.add(date.toISOString().split('T')[0]);

            const dayOfWeek = date.getDay();
            if (dayOfWeek === 6) {
                const monday = new Date(date);
                monday.setDate(date.getDate() + 2);
                holidays.add(monday.toISOString().split('T')[0]);
            } else if (dayOfWeek === 0) {
                const monday = new Date(date);
                monday.setDate(date.getDate() + 1);
                holidays.add(monday.toISOString().split('T')[0]);
            }
        });

        // Майские праздники
        const may1 = new Date(year, 4, 1);
        const may9 = new Date(year, 4, 9);
        for (let d = new Date(may1); d <= may9; d.setDate(d.getDate() + 1)) {
            holidays.add(d.toISOString().split('T')[0]);
        }

        return holidays;
    }

    const holidaysCache = {};

    function isHoliday(date) {
        const year = date.getFullYear();
        if (!holidaysCache[year]) {
            holidaysCache[year] = generateRussianHolidays(year);
        }
        const dateStr = date.toISOString().split('T')[0];
        return holidaysCache[year].has(dateStr);
    }

    function getWorkdaysLeftInQuarter() {
        const now = new Date();
        const moscowTime = new Date(now.toLocaleString('en-US', { timeZone: 'Europe/Moscow' }));
        const currentQuarter = Math.floor(moscowTime.getMonth() / 3);
        const endOfQuarter = new Date(moscowTime.getFullYear(), (currentQuarter + 1) * 3, 0);

        let workdays = 0;
        let currentDate = new Date(moscowTime);
        currentDate.setHours(0, 0, 0, 0);

        while (currentDate <= endOfQuarter) {
            const dayOfWeek = currentDate.getDay();
            if (dayOfWeek !== 0 && dayOfWeek !== 6) {
                if (!isHoliday(currentDate)) {
                    workdays++;
                }
            }
            currentDate.setDate(currentDate.getDate() + 1);
        }

        const withBuffer = Math.round(workdays * 0.95);
        return withBuffer;
    }

    // ============ ФУНКЦИИ ОКРАСКИ ЗАДАЧ ============

    // Определяем тип задачи по тексту
    function detectTaskType(text) {
        if (!text) return null;

        // Проверяем все известные типы
        for (const type of Object.keys(TASK_COLORS)) {
            // Ищем паттерны вида "TYPE:" или "**TYPE:**" или просто "TYPE"
            const patterns = [
                new RegExp(`^\\s*\\*\\*${type}\\*\\*:`, 'i'),
                new RegExp(`^\\s*${type}:`, 'i'),
                new RegExp(`^\\s*${type}\\s`, 'i'),
                new RegExp(`\\[${type}\\]`, 'i')
            ];

            if (patterns.some(pattern => pattern.test(text))) {
                return type;
            }
        }

        return null;
    }

    // Проверяем, находится ли задача в колонке QUEUE_HUYE
    function isInLowPriorityColumn(taskElement) {
        // Ищем родительскую секцию (колонку)
        const section = taskElement.closest('.board_section');
        if (!section) return false;

        // Проверяем aria-label секции
        const ariaLabel = section.getAttribute('aria-label');
        if (ariaLabel && (ariaLabel.includes('QUEUE_HUYE') || ariaLabel.includes('HUYE'))) {
            return true;
        }

        // Дополнительно проверяем заголовок колонки
        const columnTitle = section.querySelector('.board_section__title .simple_content');
        if (columnTitle) {
            const titleText = columnTitle.textContent.trim();
            return titleText.includes('QUEUE_HUYE') || titleText.includes('HUYE');
        }

        return false;
    }

    // Применяем окраску к задаче
    function colorizeTask(taskElement) {
        if (!taskElement || !taskElement.classList.contains('board_task')) return;

        // Удаляем все существующие классы окраски
        taskElement.classList.remove('task-colored', 'task-low-priority');
        Object.keys(TASK_COLORS).forEach(type => {
            taskElement.classList.remove(`task-type-${type.toLowerCase()}`);
        });

        // Проверяем, не находится ли в неприоритетной колонке
        if (isInLowPriorityColumn(taskElement)) {
            taskElement.classList.add('task-low-priority');
            return;
        }

        // Ищем текст задачи
        const taskContent = taskElement.querySelector('.task_content');
        if (!taskContent) return;

        const taskText = taskContent.textContent.trim();
        const taskType = detectTaskType(taskText);

        if (taskType) {
            taskElement.classList.add('task-colored');
            taskElement.classList.add(`task-type-${taskType.toLowerCase()}`);
        }
    }

    // Окрашиваем все задачи на странице
    function colorizeAllTasks() {
        const tasks = document.querySelectorAll('.board_task');
        tasks.forEach(task => colorizeTask(task));
    }

    // ============ ФУНКЦИИ ЗАМЕНЫ ПЛЕЙСХОЛДЕРОВ ============

    function replacePlaceholdersInElement(element) {
        if (element.nodeType === Node.TEXT_NODE) {
            let modified = false;
            let text = element.textContent;

            if (text.includes('$date')) {
                text = text.replace(/\$date/g, getMoscowDate());
                modified = true;
            }

            if (text.includes('$left')) {
                text = text.replace(/\$left/g, getWorkdaysLeftInQuarter());
                modified = true;
            }

            if (modified) {
                element.textContent = text;
            }
        } else if (element.nodeType === Node.ELEMENT_NODE) {
            element.childNodes.forEach(child => replacePlaceholdersInElement(child));
        }
    }

    function replaceAllPlaceholders() {
        const headers = document.querySelectorAll('[data-testid="large-header"] h1');
        headers.forEach(header => {
            replacePlaceholdersInElement(header);
        });

        const allElements = document.querySelectorAll('*');
        allElements.forEach(element => {
            if (element.childNodes.length > 0) {
                const html = element.innerHTML;
                if (html.includes('$date') || html.includes('$left')) {
                    replacePlaceholdersInElement(element);
                }
            }
        });
    }

    // ============ ИНИЦИАЛИЗАЦИЯ ============

    // Внедряем стили
    injectStyles();

    // Запускаем замену при загрузке
    replaceAllPlaceholders();

    // Окрашиваем задачи при загрузке
    setTimeout(colorizeAllTasks, 500);

    // Наблюдаем за изменениями DOM
    const observer = new MutationObserver((mutations) => {
        let needsRecolor = false;

        mutations.forEach((mutation) => {
            mutation.addedNodes.forEach((node) => {
                if (node.nodeType === Node.ELEMENT_NODE) {
                    // Заменяем плейсхолдеры
                    replacePlaceholdersInElement(node);

                    // Если добавлена задача или колонка, перекрашиваем
                    if (node.classList &&
                        (node.classList.contains('board_task') ||
                         node.querySelector('.board_task'))) {
                        needsRecolor = true;
                    }
                }
            });
        });

        if (needsRecolor) {
            setTimeout(colorizeAllTasks, 100);
        }
    });

    observer.observe(document.body, {
        childList: true,
        subtree: true
    });

    // Периодически обновляем
    setInterval(() => {
        replaceAllPlaceholders();
        colorizeAllTasks();
    }, 2000);

    // Отладочная информация
    console.log('✅ Todoist Enhanced активирован');
    console.log('📅 Текущая дата МСК:', getMoscowDate());
    console.log('📊 Рабочих дней до конца квартала (с -5%):', getWorkdaysLeftInQuarter());
    console.log('🎨 Доступные типы задач:', Object.keys(TASK_COLORS).join(', '));
})();
```
