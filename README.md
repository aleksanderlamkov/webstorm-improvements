# WebStorm Improvements

> Мои настройки, плагины, сниппеты и шаблоны кода из видеогайда:
[WebStorm настройки для быстрой и удобной работы • Плагины • Git GUI • Шаблоны и сниппеты • Обзор IDE](https://youtu.be/PLU2AuU6wlU)

## Улучшение сниппетов кода Emmet через Live Templates

- Настройка сниппетов выполняется в: [Settings | Editor | Live Templates](jetbrains://WebStorm/settings?name=Editor--Live+Templates)
- Сниппеты HTML-разметки находятся в группе "HTML/XML"

1. `<img>`:
    - Abbreviation: `img`
    - Description: `img element with all the necessary attribute`
    - Template text:
    ```html
    <img
      $ATTRS$
      src="$VAR0$"
      alt=""
      width="$VAR1$"
      height="$VAR2$"
      loading="lazy"
    />
    ```
2. `<a>`:
    - Abbreviation: `a`
    - Description: `anchor element with class attribute at the beginning`
    - Template text:
    ```html
    <a $ATTRS$ href="/">
      $END$
    </a>
    ```
3. `<button>`:
    - Abbreviation: `button`
    - Description: `button element with type="button" by default`
    - Template text:
    ```html
    <button $ATTRS$ type="button">
      $END$
    </button>
    ```
4. `<input>`:
    - Abbreviation: `input`
    - Description: `input element with all the necessary attributes`
    - Template text:
    ```html
    <input
      $ATTRS$
      id="$VAR0$"
      name="$VAR1$"
      $END$
    />
    ```
   
## Шаблоны кода (File and Code Templates)

- Настройка сниппетов выполняется в: [Settings | Editor | File and Code Templates](jetbrains://WebStorm/settings?name=Editor--File+and+Code+Templates)
- Сниппеты HTML-разметки находятся в группе "HTML/XML"

1. Обычный JSX-компонент:
   - Name: `JSX Component Folder`
   - Extension: `jsx`
   - File Name: `${NAME}/${NAME}`
   - Code:
   ```jsx
   const ${NAME} = (props) => {
     const {} = props

     return (
      <div>
        ${NAME}
      </div>
     )
   }

   export default ${NAME}
   ```
    1.1  Внутренний файл `index.js`:
    - File Name: `${NAME}/index`
    - Extension: `jsx`
    - Code:
    ```jsx
    import ${NAME} from './${NAME}'

    export default ${NAME}
    ```
2. JSX-компонент со стилями:
   - Name: `JSX Component Folder with styles`
   - Extension: `jsx`
   - File Name: `${NAME}/${NAME}`
   - Code:
   ```jsx
   #set( $fileName = ${NAME} )
   #set( $kebabName = $fileName.replaceAll("([a-z])([A-Z]+)", "$1-$2").toLowerCase() )
   import './${NAME}.scss'
   import classNames from 'classnames'
  
   const ${NAME} = (props) => {
     const {
       className,
     } = props
     
     return (
       <div
         className={classNames(className, '${kebabName}')}
       >
         ${NAME}
       </div>
     )
   }
  
   export default ${NAME}
   ```
   2.1  Внутренний файл `index.js`:
    - File Name: `${NAME}/index`
    - Extension: `jsx`
    - Code:
    ```jsx
    import ${NAME} from './${NAME}'

    export default ${NAME}
    ```
   2.2  Внутренний файл стилей:
    - File Name: `${NAME}/${NAME}`
    - Extension: `scss`
    - Code:
    ```scss
    #set( $fileName = ${NAME} )
    #set( $kebabName = $fileName.replaceAll("([a-z])([A-Z]+)", "$1-$2").toLowerCase() )
    .${kebabName} {

    } 
    ```