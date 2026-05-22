# Практическая работа №5. Работа с несколькими окнами (Activity)

Выполнила: Тристан Владислава Дмитриевна ИНС-б-о-24-2 

# Цель работы

Научиться создавать многоэкранные приложения, осуществлять навигацию между активностями (Activity) и передавать данные между ними с использованием объектов Intent и механизма startActivityForResult / onActivityResult

# Ход работы

1. Создание главной Activity.
1.1. Открыть Android Studio и создать новый проект с названием MultiWindowLab
1.2. В файле activity_main.xml создать интерфейс с двумя кнопками: "Настройки" и "Об авторе", а также добавить элемент, который будет изменяться в зависимости от выбранных настроек.

<img width="1155" height="860" alt="Снимок экрана 2026-05-22 190907" src="https://github.com/user-attachments/assets/72871e6b-0b7e-4786-aeb8-ce3601ce5ba1" />

2. Создание Activity "Настройки"
Способ 2:
2.1. Создать XML-файл разметки res/layout/activity_settings.xml
2.2. Создать Java-класс SettingsActivity, унаследовать его от AppCompatActivity и переопределить метод onCreate, указав setContentViev(R.layouy.activity_settings);
2.3. Зарегестрировать Activity в AndroidManifest.xml

Код для activity_settings.xml

<img width="660" height="871" alt="Снимок экрана 2026-05-22 192347" src="https://github.com/user-attachments/assets/5eb6735a-7057-42ac-b910-1ba761f2801a" />

Код для SettingsAcyivity.java

<img width="609" height="1002" alt="Снимок экрана 2026-05-22 192450" src="https://github.com/user-attachments/assets/29bd6f81-a0d3-4c4e-af48-3035d3681f38" />

3. Создание Activity "Об авторе"

Аналогично создать AboutActivity с простой информацией  об авторе (ФИО, группа, возможно фото). В этой Activity не требуется возвращать результат, поэтому используем обычный startActivity()

Код для activity_about.xml

<img width="614" height="856" alt="Снимок экрана 2026-05-22 193829" src="https://github.com/user-attachments/assets/522fdf78-ba3d-4455-89f5-ebb1c1727b66" />

Код для AboutActivity.java

<img width="567" height="511" alt="Снимок экрана 2026-05-22 193913" src="https://github.com/user-attachments/assets/0db127fe-ef10-48e4-90a1-30f5f22bdb23" />

4. Реализация навигации в MainActivity
   
В MainActivity.java добавить обработчики для кнопок и реализовать получение результата из SettingsActivity

Код для MainActivity.java 

```java
package com.example.multiwindowlab;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;
import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private static final int REQUEST_CODE_SETTINGS = 1;
    private TextView tvResult;
    private View mainLayout;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button btnSettings = findViewById(R.id.btnSettings);
        Button btnAbout = findViewById(R.id.btnAbout);
        tvResult = findViewById(R.id.tvResult);
        mainLayout = findViewById(R.id.main); // если задан id для корневого layout

        btnSettings.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent(MainActivity.this, SettingsActivity.class);
                startActivityForResult(intent, REQUEST_CODE_SETTINGS);
            }
        });

        btnAbout.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent(MainActivity.this, AboutActivity.class);
                startActivity(intent);
            }
        });
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == REQUEST_CODE_SETTINGS) {
            if (resultCode == RESULT_OK && data != null) {
                String color = data.getStringExtra("COLOR");
                tvResult.setText("Выбран цвет: " + color);

                // Изменяем цвет фона в зависимости от выбранного цвета
                switch (color) {
                    case "red":
                        mainLayout.setBackgroundColor(getResources().getColor(android.R.color.holo_red_light));
                        break;
                    case "green":
                        mainLayout.setBackgroundColor(getResources().getColor(android.R.color.holo_green_light));
                        break;
                    case "blue":
                        mainLayout.setBackgroundColor(getResources().getColor(android.R.color.holo_blue_light));
                        break;
                }
            }
        }
    }
}
```
Приложение было запущено. При нажатии на кнопку "Настройки" текущая MainActivityсменяется на SettingsActivity. Аналогичное поведение при нажатии на кнопку "Об авторе". В открытой SettingsActivity есть возможность изменить цвет фона для MainActivity, а в AboutActivity можно посмотреть имя автора.

<img width="528" height="1174" alt="Снимок экрана 2026-05-22 194708" src="https://github.com/user-attachments/assets/d5e7f1d2-1707-4534-a8cf-01950660df89" />


<img width="527" height="1163" alt="Снимок экрана 2026-05-22 194719" src="https://github.com/user-attachments/assets/2818c863-14fe-4f82-9f7f-2fe3ab7f0a25" />

<img width="524" height="1170" alt="Снимок экрана 2026-05-22 194729" src="https://github.com/user-attachments/assets/90316336-a404-43f7-8305-5fcfb8d09fd0" />


<img width="523" height="1171" alt="Снимок экрана 2026-05-22 194739" src="https://github.com/user-attachments/assets/e2dec20a-ef2c-4356-8b60-000a4bdf080b" />

# Задание для самостоятельного выполнения
Необходимо выбрать вариант согласно списку и реализовать приложение с двумя дополнительными активностями: экран настроек и экран "Об авторе". На главном экране должно отображаться применение настроек.

Вариант 9: Смена типа фигур (круг, овал, кольцо), отображаемых в ImageView

<img width="528" height="1167" alt="Снимок экрана 2026-05-22 195950" src="https://github.com/user-attachments/assets/3e19666f-168f-4e31-af7f-7a7a59c7c314" />

<img width="519" height="1163" alt="Снимок экрана 2026-05-22 200008" src="https://github.com/user-attachments/assets/44a3bb30-55c3-41a0-9316-cc40b4e090d6" />

<img width="528" height="1172" alt="Снимок экрана 2026-05-22 200019" src="https://github.com/user-attachments/assets/15812d22-5fcf-411c-aad5-cd16150d1793" />

<img width="517" height="1164" alt="Снимок экрана 2026-05-22 200138" src="https://github.com/user-attachments/assets/39eb37f0-e35c-49d6-be0d-28aa1a71a8f9" />

# Контрольные вопросы 
1. Что такое Intent? Какие существуют типы Intent (явные и неявные)? Приведите примеры использования каждого типа. Intent- это "намерение", объект для связи между компонентами Android (Activity, Service, BroadcastReceiver). Он описывает действие, которое нужно выполнить. Intent различают по типам: Явный(Explicit) - точно указывает, какой класс компонента нужно запустить. Пример: Переход между Activity внутри приложения. Неявный(Implicit) - Описывает действие (например, просмотр веб-страницы), а система выбирает подходящее приложение. Пример: Открытие ссылки, отправка email.

2. Как передать данные из одной Activity в другую с помощью Intent? Какие ограничения на типы передаваемых данных существуют? Ограничения на типы данных: Можно передавать - все примитивы(int, boolean, float...); String, CharSequence; Serializble объекты; Parcelable объекты; ArrayList, Bundle. Нельзя передавать - Произвольные объекты ( без implements Serializable); Bitmap (очень большие); Context, Activity; Объекты с циклическими ссылками.
3. В чем разница между методами startActivity() И startactivityuForResult()? startActivity() - Просто заупскает новую Activity, результаат не нужен. startActivityForResult - запускает Acctivity и ожидает результат.
4. Опишите назначения методов setResult() и finish() в контексте возврата данных из дочерней Activity/ srtResult() - Устанавливает ркзультат (код и данные) перед закрытием Activity. finish() - Закрывает Activity и возвращает управление родительской Activity.
5. Что произойдет, если не заригистрировать Activity в файле AndroidManifest.xml? Приложение упадет с ошибкой ActivityNotFoundException.
6.  Какие методы жизненного цикла Activity вызываются при переходе от MainActivity к SettingsActivity и при возврате обратно? MainActivity: onCreate → onStart → onResume → (нажата кнопка) → onPause → onStop
SettingsActivity: onCreate → onStart → onResume → (нажата назад) → onPause → onStop → onDestroy
MainActivity: onRestart → onStart → onResume
7.Для чего используется requestCode в методе startActivityForResult()? Как обрабатываются несколько различных запросов в onActivityResult()? Назначение requestCode:
Уникальный идентификатор запроса, чтобы различать, какая Activity вернула результат, когда запущено несколько разных Activity на получение результата. Обработка нескольких запросов:
// Константы для разных запросов
private static final int REQUEST_SETTINGS = 1;
private static final int REQUEST_ABOUT = 2;
private static final int REQUEST_PICK_IMAGE = 3;

// Запуск разных Activity
startActivityForResult(settingsIntent, REQUEST_SETTINGS);
startActivityForResult(aboutIntent, REQUEST_ABOUT);
startActivityForResult(imageIntent, REQUEST_PICK_IMAGE);

// Обработка результатов
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    
    if (resultCode == RESULT_OK) {
        switch (requestCode) {
            case REQUEST_SETTINGS:
                // Обработка результата от SettingsActivity
                String color = data.getStringExtra("color");
                break;
            case REQUEST_ABOUT:
                // Обработка результата от AboutActivity
                String message = data.getStringExtra("message");
                break;
            case REQUEST_PICK_IMAGE:
                // Обработка результата от выбора изображения
                Uri imageUri = data.getData();
                break;
        }
    }
}
