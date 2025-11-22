# Kanban Task Highlighting
<img width="1424" height="930" alt="image" src="https://github.com/user-attachments/assets/fb2ab4fc-2528-4932-950a-ae76fa26867b" />

### Add Timer
<img width="1424" height="930" alt="image" src="https://github.com/user-attachments/assets/099150c6-d290-42a4-bd18-fd20555f7be4" />


```js
// ==UserScript==
// @name         Todoist - Colors + Date + Timers
// @namespace    http://tampermonkey.net/
// @version      5.1
// @description  Colors tasks, replaces dates, and adds per-task timers (improved)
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
        'DEV': { background: 'rgba(59, 130, 246, 0.08)', border: '#3b82f6', label: '#3b82f6' },
        'TECH': { background: 'rgba(147, 51, 234, 0.08)', border: '#9333ea', label: '#9333ea' },
        'FIX': { background: 'rgba(239, 68, 68, 0.08)', border: '#ef4444', label: '#ef4444' },
        'SPIKE': { background: 'rgba(6, 182, 212, 0.08)', border: '#06b6d4', label: '#06b6d4' },
        'DO': { background: 'rgba(234, 179, 8, 0.08)', border: '#eab308', label: '#eab308' },
        'BUY': { background: 'rgba(255, 165, 0, 0.08)', border: '#FFA500', label: '#FFA500' },
        'READ': { background: 'rgba(20, 184, 166, 0.08)', border: '#14b8a6', label: '#14b8a6' },
        'WRITE': { background: 'rgba(99, 102, 241, 0.08)', border: '#6366f1', label: '#6366f1' },
        'MEET': { background: 'rgba(244, 63, 94, 0.08)', border: '#f43f5e', label: '#f43f5e' },
        'REVIEW': { background: 'rgba(217, 70, 239, 0.08)', border: '#d946ef', label: '#d946ef' },
        'DEPLOY': { background: 'rgba(153, 27, 27, 0.08)', border: '#991b1b', label: '#991b1b' },
        'TEST': { background: 'rgba(34, 197, 94, 0.08)', border: '#22c55e', label: '#22c55e' },
        'DOC': { background: 'rgba(100, 116, 139, 0.08)', border: '#64748b', label: '#64748b' },
        'REFACTOR': { background: 'rgba(71, 85, 105, 0.08)', border: '#475569', label: '#475569' }
    };

    // ============ СОСТОЯНИЕ ТАЙМЕРОВ ============
    let activeTimers = JSON.parse(localStorage.getItem('todoist_custom_timers') || '{}');
    let lastInteractTask = null;
    let notifiedTimers = new Set(); // Для отслеживания уже показанных уведомлений

    // ============ ВНЕДРЕНИЕ СТИЛЕЙ ============
    function injectStyles() {
        const styleId = 'todoist-enhanced-styles';
        if (document.getElementById(styleId)) return;

        const style = document.createElement('style');
        style.id = styleId;

        let css = `
            /* Стили цветов задач */
            .task-colored { transition: all 0.2s ease; }
            .task-colored:hover { transform: translateY(-1px); box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); }
        `;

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

        css += `
            /* Неприоритетные задачи */
            .task-low-priority {
                background: rgba(156, 163, 175, 0.05) !important;
                border-left: 2px solid #d1d5db !important;
                opacity: 0.6 !important;
                border-radius: 6px !important;
            }

            /* Улучшенный таймер на задаче */
            .timer-badge {
                position: relative;
                display: inline-flex;
                align-items: center;
                gap: 6px;
                background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%);
                color: #991b1b;
                padding: 4px 10px;
                border-radius: 6px;
                font-size: 12px;
                font-weight: 600;
                margin-left: 8px;
                border: 1px solid #fca5a5;
                overflow: hidden;
                min-width: 70px;
            }

            .timer-progress-bar {
                position: absolute;
                left: 0;
                top: 0;
                height: 100%;
                background: rgba(239, 68, 68, 0.2);
                transition: width 1s linear;
                pointer-events: none;
            }

            .timer-badge-content {
                position: relative;
                z-index: 1;
                display: flex;
                align-items: center;
                gap: 4px;
            }

            .timer-stop-btn {
                background: rgba(239, 68, 68, 0.2);
                border: none;
                border-radius: 3px;
                color: #991b1b;
                cursor: pointer;
                padding: 2px 6px;
                font-size: 11px;
                font-weight: bold;
                transition: all 0.2s;
            }

            .timer-stop-btn:hover {
                background: rgba(239, 68, 68, 0.4);
                transform: scale(1.05);
            }

            /* Модальное окно для установки таймера */
            .timer-modal-overlay {
                position: fixed;
                top: 0;
                left: 0;
                right: 0;
                bottom: 0;
                background: rgba(0, 0, 0, 0.5);
                display: flex;
                align-items: center;
                justify-content: center;
                z-index: 100000;
                animation: fadeIn 0.2s;
            }

            @keyframes fadeIn {
                from { opacity: 0; }
                to { opacity: 1; }
            }

            .timer-modal-content {
                background: white;
                padding: 24px;
                border-radius: 12px;
                box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.2);
                min-width: 340px;
                animation: slideUp 0.3s;
            }

            @keyframes slideUp {
                from {
                    transform: translateY(20px);
                    opacity: 0;
                }
                to {
                    transform: translateY(0);
                    opacity: 1;
                }
            }

            .timer-modal-content h3 {
                margin: 0 0 8px 0;
                font-size: 18px;
                font-weight: 600;
                color: #1f2937;
            }

            .timer-modal-hint {
                margin: 0 0 16px 0;
                font-size: 13px;
                color: #6b7280;
            }

            .timer-input {
                width: 100%;
                padding: 12px 14px;
                border: 2px solid #e5e7eb;
                border-radius: 8px;
                font-size: 15px;
                transition: border-color 0.2s;
                box-sizing: border-box;
                font-family: inherit;
            }

            .timer-input:focus {
                outline: none;
                border-color: #3b82f6;
            }

            .timer-input.error {
                border-color: #ef4444;
                animation: shake 0.3s;
            }

            @keyframes shake {
                0%, 100% { transform: translateX(0); }
                25% { transform: translateX(-5px); }
                75% { transform: translateX(5px); }
            }

            .timer-quick-buttons {
                display: flex;
                gap: 8px;
                margin: 12px 0;
            }

            .timer-quick-btn {
                flex: 1;
                padding: 8px;
                background: #f3f4f6;
                border: 1px solid #e5e7eb;
                border-radius: 6px;
                cursor: pointer;
                font-size: 13px;
                transition: all 0.2s;
                color: #374151;
            }

            .timer-quick-btn:hover {
                background: #e5e7eb;
                transform: translateY(-1px);
            }

            .timer-modal-buttons {
                display: flex;
                gap: 8px;
                margin-top: 16px;
            }

            .timer-btn {
                flex: 1;
                padding: 11px 16px;
                border: none;
                border-radius: 8px;
                font-size: 14px;
                font-weight: 500;
                cursor: pointer;
                transition: all 0.2s;
            }

            .timer-btn-primary {
                background: #3b82f6;
                color: white;
            }

            .timer-btn-primary:hover {
                background: #2563eb;
                transform: translateY(-1px);
            }

            .timer-btn-secondary {
                background: #f3f4f6;
                color: #6b7280;
            }

            .timer-btn-secondary:hover {
                background: #e5e7eb;
            }

            /* Уведомление */
            .timer-notification {
                position: fixed;
                top: 20px;
                right: 20px;
                background: white;
                border-radius: 12px;
                box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
                padding: 16px 20px;
                z-index: 100001;
                min-width: 320px;
                animation: slideInRight 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
                opacity: 1;
                transition: opacity 0.3s;
            }

            @keyframes slideInRight {
                from {
                    transform: translateX(400px);
                    opacity: 0;
                }
                to {
                    transform: translateX(0);
                    opacity: 1;
                }
            }

            .timer-notification.hiding {
                opacity: 0;
                transform: translateX(400px);
            }

            .timer-notification-content {
                display: flex;
                align-items: flex-start;
                gap: 12px;
            }

            .timer-notification-icon {
                color: #3b82f6;
                flex-shrink: 0;
                animation: ring 1s ease-in-out infinite;
            }

            @keyframes ring {
                0%, 100% { transform: rotate(0deg); }
                10%, 30% { transform: rotate(-10deg); }
                20%, 40% { transform: rotate(10deg); }
            }

            .timer-notification-text {
                flex: 1;
            }

            .timer-notification-title {
                font-weight: 600;
                color: #1f2937;
                font-size: 15px;
                margin-bottom: 4px;
            }

            .timer-notification-subtitle {
                font-size: 13px;
                color: #6b7280;
                max-width: 240px;
                overflow: hidden;
                text-overflow: ellipsis;
                white-space: nowrap;
            }

            .timer-notification-close {
                background: #f3f4f6;
                border: none;
                border-radius: 6px;
                width: 28px;
                height: 28px;
                cursor: pointer;
                font-size: 18px;
                line-height: 1;
                color: #6b7280;
                flex-shrink: 0;
                transition: all 0.2s;
                display: flex;
                align-items: center;
                justify-content: center;
            }

            .timer-notification-close:hover {
                background: #e5e7eb;
                color: #374151;
            }

            /* Пункт меню */
            .custom-timer-item {
                display: flex;
                align-items: center;
                padding: 8px 12px;
                cursor: pointer;
                font-size: 13px;
                color: #202020;
                border-radius: 6px;
                transition: background 0.2s;
            }

            .custom-timer-item:hover {
                background-color: #f3f4f6;
            }

            .custom-timer-item svg {
                margin-right: 10px;
                color: #808080;
            }
        `;

        style.textContent = css;
        document.head.appendChild(style);
    }

    // ============ ЛОГИКА ДАТЫ И ПРАЗДНИКОВ ============
    function getMoscowDate() {
        const now = new Date();
        const moscowTime = new Date(now.toLocaleString('en-US', { timeZone: 'Europe/Moscow' }));
        return String(moscowTime.getDate()).padStart(2, '0');
    }

    function generateRussianHolidays(year) {
        const holidays = new Set();
        for (let day = 1; day <= 8; day++) holidays.add(new Date(year, 0, day).toISOString().split('T')[0]);
        const fixed = [{m:1,d:23}, {m:2,d:8}, {m:4,d:1}, {m:4,d:9}, {m:5,d:12}, {m:10,d:4}];
        fixed.forEach(h => {
            const d = new Date(year, h.m, h.d);
            holidays.add(d.toISOString().split('T')[0]);
            if(d.getDay()===6) holidays.add(new Date(year, h.m, h.d+2).toISOString().split('T')[0]);
            if(d.getDay()===0) holidays.add(new Date(year, h.m, h.d+1).toISOString().split('T')[0]);
        });
        const may1 = new Date(year, 4, 1); const may9 = new Date(year, 4, 9);
        for (let d = new Date(may1); d <= may9; d.setDate(d.getDate() + 1)) holidays.add(d.toISOString().split('T')[0]);
        return holidays;
    }

    const holidaysCache = {};
    function isHoliday(date) {
        const year = date.getFullYear();
        if (!holidaysCache[year]) holidaysCache[year] = generateRussianHolidays(year);
        return holidaysCache[year].has(date.toISOString().split('T')[0]);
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
            if (dayOfWeek !== 0 && dayOfWeek !== 6 && !isHoliday(currentDate)) workdays++;
            currentDate.setDate(currentDate.getDate() + 1);
        }
        return Math.round(workdays * 0.95);
    }

    // ============ ЛОГИКА ОКРАСКИ ЗАДАЧ ============
    function detectTaskType(text) {
        if (!text) return null;
        for (const type of Object.keys(TASK_COLORS)) {
            const patterns = [
                new RegExp(`^\\s*\\*\\*${type}\\*\\*:`, 'i'),
                new RegExp(`^\\s*${type}:`, 'i'),
                new RegExp(`^\\s*${type}\\s`, 'i'),
                new RegExp(`\\[${type}\\]`, 'i')
            ];
            if (patterns.some(pattern => pattern.test(text))) return type;
        }
        return null;
    }

    function isInLowPriorityColumn(taskElement) {
        const section = taskElement.closest('.board_section');
        if (!section) return false;
        const ariaLabel = section.getAttribute('aria-label') || '';
        const columnTitle = section.querySelector('.board_section__title .simple_content')?.textContent || '';
        return (ariaLabel.includes('QUEUE_HUYE') || ariaLabel.includes('HUYE') || columnTitle.includes('QUEUE_HUYE'));
    }

    function colorizeTask(taskElement) {
        if (!taskElement || !taskElement.classList.contains('board_task')) return;
        taskElement.classList.remove('task-colored', 'task-low-priority');
        Object.keys(TASK_COLORS).forEach(type => taskElement.classList.remove(`task-type-${type.toLowerCase()}`));

        if (isInLowPriorityColumn(taskElement)) {
            taskElement.classList.add('task-low-priority');
            return;
        }

        const taskContent = taskElement.querySelector('.task_content');
        if (!taskContent) return;
        const taskType = detectTaskType(taskContent.textContent.trim());

        if (taskType) {
            taskElement.classList.add('task-colored');
            taskElement.classList.add(`task-type-${taskType.toLowerCase()}`);
        }
    }

    // ============ ЛОГИКА ТАЙМЕРА ============

    function playSound() {
        try {
            const AudioContext = window.AudioContext || window.webkitAudioContext;
            const ctx = new AudioContext();

            // Тройной звук
            [0, 600, 1200].forEach(delay => {
                setTimeout(() => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.type = 'sine';
                    osc.frequency.value = 800;
                    gain.gain.setValueAtTime(0.2, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.5);
                    osc.start();
                    osc.stop(ctx.currentTime + 0.5);
                }, delay);
            });
        } catch(e) {
            console.error('Sound error:', e);
        }
    }

    // Улучшенная функция получения ID задачи
    function getTaskKey(taskElement) {
        // Пытаемся получить реальный ID задачи из ссылки
        const taskLink = taskElement.querySelector('a[href*="/app/task/"]');
        if (taskLink) {
            const match = taskLink.href.match(/\/app\/task\/(\d+)/);
            if (match) return `task-${match[1]}`;
        }

        // Резервный вариант - используем data-item-id
        const itemId = taskElement.closest('[data-item-id]')?.getAttribute('data-item-id');
        if (itemId) return `item-${itemId}`;

        // Последний резерв - текст контента (но это не идеально)
        const content = taskElement.querySelector('.task_content');
        return content ? `text-${content.textContent.trim()}` : null;
    }

    function saveTimers() {
        localStorage.setItem('todoist_custom_timers', JSON.stringify(activeTimers));
    }

    function parseTimeInput(input) {
        input = input.trim().toLowerCase();

        // Формат: "25m" или "1h" или "1h30m"
        const timeRegex = /(?:(\d+)h)?(?:(\d+)m)?/;
        const match = input.match(timeRegex);

        if (match && (match[1] || match[2])) {
            const hours = parseInt(match[1] || 0);
            const minutes = parseInt(match[2] || 0);
            return (hours * 60) + minutes;
        }

        // Формат: "1:30"
        if (input.includes(':')) {
            const parts = input.split(':');
            const hours = parseInt(parts[0] || 0);
            const minutes = parseInt(parts[1] || 0);
            return (hours * 60) + minutes;
        }

        // Просто число - считаем за минуты
        const minutes = parseInt(input);
        if (!isNaN(minutes)) return minutes;

        return null;
    }

    function setTimerForTask(taskKey, minutes) {
        const ms = minutes * 60 * 1000;
        activeTimers[taskKey] = {
            endTime: Date.now() + ms,
            totalMinutes: minutes,
            notified: false
        };
        saveTimers();
        updateTimerVisuals();
    }

    function removeTimer(taskKey) {
        delete activeTimers[taskKey];
        notifiedTimers.delete(taskKey);
        saveTimers();
        updateTimerVisuals();
    }

    function formatTime(ms) {
        const totalSeconds = Math.floor(ms / 1000);
        const minutes = Math.floor(totalSeconds / 60);
        const seconds = totalSeconds % 60;

        if (minutes >= 60) {
            const hours = Math.floor(minutes / 60);
            const mins = minutes % 60;
            return `${hours}:${String(mins).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
        }

        return `${minutes}:${String(seconds).padStart(2, '0')}`;
    }

    function showNotification(taskKey, taskText) {
        // Проверяем, не показывали ли уже уведомление
        if (notifiedTimers.has(taskKey)) return;
        notifiedTimers.add(taskKey);

        const notification = document.createElement('div');
        notification.className = 'timer-notification';
        notification.innerHTML = `
            <div class="timer-notification-content">
                <div class="timer-notification-icon">
                    <svg width="28" height="28" viewBox="0 0 24 24" fill="none">
                        <path fill="currentColor" d="M6.355 17.438a7.5 7.5 0 1 1 11.29 0l1.709 1.708a.5.5 0 0 1-.708.708l-1.708-1.709A7.47 7.47 0 0 1 12 20a7.47 7.47 0 0 1-4.938-1.855l-1.708 1.709a.5.5 0 0 1-.708-.708zM12 19a6.5 6.5 0 1 0 0-13 6.5 6.5 0 0 0 0 13"/>
                    </svg>
                </div>
                <div class="timer-notification-text">
                    <div class="timer-notification-title">⏰ Таймер завершен!</div>
                    <div class="timer-notification-subtitle" title="${taskText}">${taskText}</div>
                </div>
                <button class="timer-notification-close">×</button>
            </div>
        `;

        document.body.appendChild(notification);

        // Воспроизводим звук
        playSound();

        // Автоматически закрыть через 8 секунд
        setTimeout(() => {
            notification.classList.add('hiding');
            setTimeout(() => notification.remove(), 300);
        }, 8000);

        // Закрытие по клику
        notification.querySelector('.timer-notification-close').onclick = () => {
            notification.classList.add('hiding');
            setTimeout(() => notification.remove(), 300);
        };
    }

    function showTimerModal(taskKey) {
        // Удаляем предыдущее модальное окно если есть
        const existing = document.getElementById('timer-modal');
        if (existing) existing.remove();

        const modal = document.createElement('div');
        modal.id = 'timer-modal';
        modal.innerHTML = `
            <div class="timer-modal-overlay">
                <div class="timer-modal-content">
                    <h3>⏱️ Установить таймер</h3>
                    <p class="timer-modal-hint">Примеры: 25m, 1h, 1h30m, 1:30, 90</p>
                    <input type="text" class="timer-input" id="timer-input" placeholder="Введите время" autocomplete="off" />
                    <div class="timer-quick-buttons">
                        <button class="timer-quick-btn" data-time="15">15 мин</button>
                        <button class="timer-quick-btn" data-time="25">25 мин</button>
                        <button class="timer-quick-btn" data-time="45">45 мин</button>
                        <button class="timer-quick-btn" data-time="60">1 час</button>
                    </div>
                    <div class="timer-modal-buttons">
                        <button class="timer-btn timer-btn-primary" id="timer-start">Запустить</button>
                        <button class="timer-btn timer-btn-secondary" id="timer-cancel">Отмена</button>
                    </div>
                </div>
            </div>
        `;

        document.body.appendChild(modal);

        const input = modal.querySelector('#timer-input');
        const startBtn = modal.querySelector('#timer-start');
        const cancelBtn = modal.querySelector('#timer-cancel');
        const quickBtns = modal.querySelectorAll('.timer-quick-btn');

        setTimeout(() => input.focus(), 100);

        // Быстрые кнопки
        quickBtns.forEach(btn => {
            btn.onclick = () => {
                input.value = btn.dataset.time;
                input.focus();
            };
        });

        const handleStart = () => {
            const minutes = parseTimeInput(input.value);
            if (minutes && minutes > 0) {
                setTimerForTask(taskKey, minutes);
                modal.remove();
            } else {
                input.classList.add('error');
                setTimeout(() => input.classList.remove('error'), 500);
            }
        };

        startBtn.onclick = handleStart;
        cancelBtn.onclick = () => modal.remove();

        input.onkeypress = (e) => {
            if (e.key === 'Enter') handleStart();
            else if (e.key === 'Escape') modal.remove();
        };

        // Закрытие по клику вне
        modal.onclick = (e) => {
            if (e.target.classList.contains('timer-modal-overlay')) {
                modal.remove();
            }
        };
    }

    function updateTimerVisuals() {
        const tasks = document.querySelectorAll('.board_task');
        const now = Date.now();

        tasks.forEach(task => {
            const key = getTaskKey(task);
            const existingBadge = task.querySelector('.timer-badge');
            if (existingBadge) existingBadge.remove();

            if (key && activeTimers[key]) {
                const timer = activeTimers[key];
                const diff = timer.endTime - now;

                if (diff <= 0) {
                    // Таймер истек!
                    if (!timer.notified) {
                        const taskText = task.querySelector('.task_content')?.textContent.trim() || 'Задача';
                        showNotification(key, taskText);
                        timer.notified = true;
                        saveTimers();
                    }
                    // Показываем ИСТЕК и удаляем через 5 секунд
                    if (diff > -5000) {
                        const badge = document.createElement('span');
                        badge.className = 'timer-badge';
                        badge.style.background = 'linear-gradient(135deg, #fef3c7 0%, #fde68a 100%)';
                        badge.style.borderColor = '#fbbf24';
                        badge.style.color = '#92400e';
                        badge.innerHTML = `<div class="timer-badge-content">⏰ ИСТЕК</div>`;
                        const content = task.querySelector('.task_content');
                        if (content) content.appendChild(badge);
                    } else {
                        // Удаляем совсем
                        delete activeTimers[key];
                        saveTimers();
                    }
                } else {
                    // Показываем таймер
                    const timeStr = formatTime(diff);
                    const totalMs = timer.totalMinutes * 60 * 1000;
                    const progress = ((totalMs - diff) / totalMs) * 100;

                    const badge = document.createElement('span');
                    badge.className = 'timer-badge';
                    badge.innerHTML = `
                        <div class="timer-progress-bar" style="width: ${progress}%"></div>
                        <div class="timer-badge-content">
                            ⏳ ${timeStr}
                            <button class="timer-stop-btn">×</button>
                        </div>
                    `;

                    const content = task.querySelector('.task_content');
                    if (content) content.appendChild(badge);

                    // Кнопка остановки
                    badge.querySelector('.timer-stop-btn').onclick = (e) => {
                        e.stopPropagation();
                        removeTimer(key);
                    };
                }
            }
        });
    }

    function injectTimerMenuItem(menuList) {
        if (menuList.querySelector('.custom-timer-item')) return;

        const deleteBtn = menuList.querySelector('[data-action-hint="task-overflow-menu-delete"]');
        if (!deleteBtn) return;

        const timerBtn = document.createElement('div');
        timerBtn.className = 'custom-timer-item';
        timerBtn.setAttribute('role', 'menuitem');
        timerBtn.setAttribute('tabindex', '-1');

        const iconSvg = `<svg width="24" height="24" viewBox="0 0 24 24" fill="none"><path d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 22 12 22Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 6V12L16 14" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>`;

        timerBtn.innerHTML = `${iconSvg}<div>⏱️ Таймер</div>`;

        timerBtn.addEventListener('click', (e) => {
            document.body.click();

            if (lastInteractTask) {
                const taskKey = getTaskKey(lastInteractTask);
                if (!taskKey) return;

                if (activeTimers[taskKey]) {
                    if (confirm('Сбросить текущий таймер?')) {
                        removeTimer(taskKey);
                    }
                } else {
                    showTimerModal(taskKey);
                }
            }
        });

        deleteBtn.parentNode.insertBefore(timerBtn, deleteBtn);
    }

    // ============ ГЛОБАЛЬНЫЕ ОБРАБОТЧИКИ ============

    document.addEventListener('contextmenu', (e) => {
        const task = e.target.closest('.board_task');
        if (task) lastInteractTask = task;
    }, true);

    document.addEventListener('click', (e) => {
        const moreMenuBtn = e.target.closest('[aria-label="More actions"], [aria-haspopup="menu"]');
        if (moreMenuBtn) {
             const task = moreMenuBtn.closest('.board_task');
             if (task) lastInteractTask = task;
        }
    }, true);

    const observer = new MutationObserver((mutations) => {
        mutations.forEach((mutation) => {
            mutation.addedNodes.forEach((node) => {
                if (node.nodeType === Node.ELEMENT_NODE) {
                    if (node.getAttribute('role') === 'menu' || node.querySelector('[role="menu"]')) {
                         const menuList = node.classList.contains('reactist_menulist') ? node : node.querySelector('.reactist_menulist');
                         if (menuList) injectTimerMenuItem(menuList);
                    }

                    replacePlaceholdersInElement(node);
                    if (node.classList && (node.classList.contains('board_task') || node.querySelector('.board_task'))) {
                        setTimeout(() => {
                             if(node.classList.contains('board_task')) colorizeTask(node);
                             else node.querySelectorAll('.board_task').forEach(colorizeTask);
                        }, 50);
                    }
                }
            });
        });
    });

    // ============ ЗАМЕНА ТЕКСТА ($date, $left) ============
    function replacePlaceholdersInElement(element) {
        if (element.nodeType === Node.TEXT_NODE) {
            let text = element.textContent;
            let modified = false;
            if (text.includes('$date')) { text = text.replace(/\$date/g, getMoscowDate()); modified = true; }
            if (text.includes('$left')) { text = text.replace(/\$left/g, getWorkdaysLeftInQuarter()); modified = true; }
            if (modified) element.textContent = text;
        } else if (element.nodeType === Node.ELEMENT_NODE) {
            element.childNodes.forEach(replacePlaceholdersInElement);
        }
    }

    function runGlobalUpdates() {
        const headers = document.querySelectorAll('[data-testid="large-header"] h1');
        headers.forEach(replacePlaceholdersInElement);
        const tasks = document.querySelectorAll('.board_task');
        tasks.forEach(colorizeTask);
        updateTimerVisuals();
    }

    // ============ ЗАПУСК ============
    injectStyles();
    runGlobalUpdates();

    setInterval(updateTimerVisuals, 1000);
    setInterval(runGlobalUpdates, 3000);

    observer.observe(document.body, { childList: true, subtree: true });

    console.log('✅ Todoist Enhanced: Loaded (v5.1)');
    console.log('📅 Дата МСК:', getMoscowDate());
    console.log('📊 Рабочих дней (-5%):', getWorkdaysLeftInQuarter());
})();
```
