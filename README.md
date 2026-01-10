import random
import time

def generate_expression(category):
    """Генерация математического выражения в зависимости от категории"""
    if category == '+':
        a = random.randint(1, 100)
        b = random.randint(1, 100)
        expression = f"{a} + {b}"
        correct_answer = a + b
    
    elif category == '-':
        a = random.randint(1, 100)
        b = random.randint(1, 100)
        # Убедимся, что результат не отрицательный
        if a < b:
            a, b = b, a
        expression = f"{a} - {b}"
        correct_answer = a - b
    
    elif category == '*':
        a = random.randint(1, 100)
        b = random.randint(1, 100)
        expression = f"{a} * {b}"
        correct_answer = a * b
    
    elif category == '/':
        # Делитель от 1 до 10, частное целое
        b = random.randint(1, 10)
        correct_answer = random.randint(1, 10)  # Частное
        a = b * correct_answer  # Делимое
        # Проверим, что делимое не превышает 100
        while a > 100:
            b = random.randint(1, 10)
            correct_answer = random.randint(1, 10)
            a = b * correct_answer
        expression = f"{a} / {b}"
    
    else:
        # По умолчанию сложение
        a = random.randint(1, 100)
        b = random.randint(1, 100)
        expression = f"{a} + {b}"
        correct_answer = a + b
    
    return expression, correct_answer

def solve_math_problems():
    """Основная функция приложения"""
    print("=" * 50)
    print("МАТЕМАТИЧЕСКИЙ ТРЕНАЖЕР")
    print("=" * 50)
    
    # Выбор категории
    print("\nВыберите категорию примеров:")
    print("+ - сложение")
    print("- - вычитание")
    print("* - умножение")
    print("/ - деление")
    
    while True:
        category = input("\nВведите символ операции (+, -, *, /): ").strip()
        if category in ['+', '-', '*', '/']:
            break
        print("Некорректный ввод! Пожалуйста, выберите одну из операций: +, -, *, /")
    
    # Настройки теста
    total_problems = 10
    correct_answers = 0
    total_time = 0
    problems_data = []
    
    print(f"\nРешите {total_problems} примеров:")
    print("-" * 30)
    
    # Решение примеров
    for problem_num in range(1, total_problems + 1):
        # Генерация выражения
        expression, correct_answer = generate_expression(category)
        
        # Засекаем время от генерации до получения ответа
        generation_start = time.time()
        
        # Вывод примера
        print(f"\nПример {problem_num}/{total_problems}: {expression} = ?")
        display_time = time.time()
        time_to_display = display_time - generation_start
        
        # Получение ответа от пользователя
        input_start = time.time()
        
        while True:
            try:
                user_answer = input("Ваш ответ: ").strip()
                if user_answer:  # Проверяем, что ответ не пустой
                    user_answer = int(user_answer)
                    break
                else:
                    print("Пожалуйста, введите число!")
            except ValueError:
                print("Пожалуйста, введите целое число!")
        
        input_end = time.time()
        
        # Расчет времени решения
        time_to_solve = input_end - input_start
        total_time_problem = input_end - generation_start
        
        # Проверка ответа
        is_correct = (user_answer == correct_answer)
        if is_correct:
            correct_answers += 1
            print("✓ Правильно!")
        else:
            print(f"✗ Неправильно. Правильный ответ: {correct_answer}")
        
        # Сохраняем данные о примере
        problems_data.append({
            'expression': expression,
            'user_answer': user_answer,
            'correct_answer': correct_answer,
            'time_to_display': time_to_display,
            'time_to_solve': time_to_solve,
            'total_time': total_time_problem,
            'is_correct': is_correct
        })
        
        total_time += total_time_problem
        
        print(f"Время: {total_time_problem:.2f} сек.")
        print("-" * 30)
    
    # Вывод результатов
    print("\n" + "=" * 50)
    print("РЕЗУЛЬТАТЫ ТЕСТА")
    print("=" * 50)
    
    print(f"\nКатегория: {category}")
    print(f"Всего примеров: {total_problems}")
    print(f"Правильных ответов: {correct_answers}")
    print(f"Неправильных ответов: {total_problems - correct_answers}")
    print(f"Общее время решения: {total_time:.2f} сек.")
    print(f"Среднее время на пример: {total_time/total_problems:.2f} сек.")
    
    # Расчет процента правильных ответов
    accuracy = (correct_answers / total_problems) * 100
    print(f"Точность: {accuracy:.1f}%")
    
    # Детальная статистика по каждому примеру
    print("\n" + "-" * 50)
    print("ДЕТАЛЬНАЯ СТАТИСТИКА:")
    print("-" * 50)
    
    for i, problem in enumerate(problems_data, 1):
        status = "✓" if problem['is_correct'] else "✗"
        print(f"{i}. {problem['expression']} = {problem['correct_answer']}")
        print(f"   Ваш ответ: {problem['user_answer']} {status}")
        print(f"   Время отображения: {problem['time_to_display']:.3f} сек.")
        print(f"   Время решения: {problem['time_to_solve']:.2f} сек.")
        print(f"   Общее время: {problem['total_time']:.2f} сек.")
        print()
    
    # Оценка результатов
    print("\n" + "=" * 50)
    print("ОЦЕНКА:")
    
    if accuracy == 100:
        print("Отлично! Все ответы правильные! ★★★★★")
    elif accuracy >= 80:
        print("Хорошо! Отличный результат! ★★★★☆")
    elif accuracy >= 60:
        print("Неплохо! Есть куда стремиться! ★★★☆☆")
    elif accuracy >= 40:
        print("Старайтесь лучше! ★★☆☆☆")
    else:
        print("Нужно больше практики! ★☆☆☆☆")
    
    # Предложение пройти тест еще раз
    print("\n" + "=" * 50)
    while True:
        again = input("\nХотите пройти тест еще раз? (да/нет): ").strip().lower()
        if again in ['да', 'д', 'yes', 'y']:
            print("\n" * 3)
            solve_math_problems()
            return
        elif again in ['нет', 'н', 'no', 'n']:
            print("\nСпасибо за использование математического тренажера!")
            print("До свидания!")
            break
        else:
            print("Пожалуйста, введите 'да' или 'нет'")

# Запуск приложения
if __name__ == "__main__":
    solve_math_problems()
