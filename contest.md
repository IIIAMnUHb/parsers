## Чит-скрипт который отображает информацию о 100% ответе - который находится на поле
### Использование:
- Откройте консоль браузера сочитанием клавиш `Ctrl + Shift + I` либо `F12`
- Напишите с помощью клавиатуры в консоль браузера `allow pasting` (копирование запрещено)
- Отправьте с помощью клавиши `Enter`
- Далее скопируйте код ниже, и вставьте его в консоль браузера
- Дождитесь загрузки ответов
После выполнения всех действий выше - у вас в левом верхнем углу вопроса будет появлятся ответ.
**ПОСЛЕ ВВОДА СКРИПТА НЕ ОБНОВЛЯЙТЕ СТРАНИЦУ, ИНАЧЕ СКРИПТ СБРОСИТСЯ И ОТПРАВЛЯТЬ ЕГО ЕЩЕ РАЗ**
```js
console.log('Загрузка ответов...');
fetch('https://raw.githubusercontent.com/IIIAMnUHb/parsers/refs/heads/main/contest_small.txt')
    .then(e => e.text())
    .then(raw => {
        console.log('Ответы загружены. Скрипт запущен')
        const list = raw.split('\n').map(x => x.split('\t'));
        socket._socket.addEventListener('message', ({data}) => {
            const json = JSON.parse(data);
            if(json?.a[1]?.battle?.question?.id) {
                console.log('QID',json.a[1].battle.question.id);
                const answer = list.find(e => e[0] == json.a[1].battle.question.id);
                const questionDOM = document.querySelector('.question');
                document.querySelector('#answerSHH')?.remove();
                const element = document.createElement('p');
                element.id = 'answerSHH'
                element.innerText = answer?.[1] || 'Ответ не найден';
                element.style.backgroundColor = 'white';
                element.style.color = 'black';
                element.style.fontSize = '20px';
                element.style.position = 'absolute';
                element.style.left = 0;
                element.style.top = 0;
                questionDOM.appendChild(element);
            }
        })  
    })
```
