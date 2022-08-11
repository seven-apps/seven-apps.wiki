## Config Theme

```js
// ./src/app.js

import {
  configTheme,
  withSevenTheme,
} from '@sevenapps/theme'

import {
  Box,
  Text,
} from '@sevenapps/ui'

configTheme(withSevenTheme({}))

const App = () => {
  return (
    <Box>
      <Text>Hello World!</Text>
    </Box>
  )
}
```
Para adicionar um customTheme basta passar um objeto com as configurações


```js
const custonTheme = {
  color: {
    primary: '#435908'
  },
  size: {
    small: 5,
  },
  componets: {
    Box: {
      config: {},
      baseStyle: {},
      variants:{}
    }
  }
};

configTheme(withSevenTheme(custonTheme))

// ou 

configTheme(custonTheme)
```
____

## 🤖 Todas cores e alias so funcionam com o `withSevenTheme`

### Colors
https://chakra-ui.com/docs/styled-system/theme

### font Size
| alias | value |
| ----- | ----- |
| 3xs | 8|
| 2xs| 10|
| xs| 12|
| sm| 14|
|  md| 16|
|  lg| 18|
|  xl| 20|
|  2xl| 22|
|  3xl| 24|

### size
| alias | value |
|-------|-------|
|  xs| 4|
|  sm| 8|
|  md| 12|
|  lg| 16|
|  xl| 20|
|  2xl| 24|