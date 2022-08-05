 react-hook-form

## 1. Form
```js
import React from 'react';
import { Form, Input, Button } from '@sevenapps/ui'
import * as yup from 'yup'

const schema = yup
  .object({
    name: yup.string().required('nome é obrigatorio'),
    cpf: yup.string().required('cpf é obrigatorio'),
  })
  .required()


export const App = () => {
  const onSubmit = (data) => console.log(data)

  return (
    <Form validation={schema} onSubmit={onSubmit}>
      <Input
        placeholder="nome"
        name="name"
        onChange={(txt) => console.log(txt)}
      />
      <Input name="cpf" mask="BRL_CPF" placeholder="CPF" mt="md" />
      <Button mt="md" type="submit">
        Avançar
      </Button>
    </Form>
  )
}
```


## 2. FormControl
```js
import React from 'react';
import { Form, Input, Button } from '@sevenapps/ui'
import * as yup from 'yup'

const schema = yup
  .object({
    name: yup.string().required('nome é obrigatorio'),
    cpf: yup.string().required('cpf é obrigatorio'),
  })
  .required()


export const App = () => {
   const { handleSubmit, control } = useForm({
     resolver: yupResolver(schema),
   })

   const onSubmit = (data) => console.log(data)

  return (
    <FormControl control={control} handleSubmit={handleSubmit(onSubmit)}>
      <Input
        placeholder="nome"
        name="name"
        onChange={(txt) => console.log(txt)}
      />
      <Input name="cpf" mask="BRL_CPF" placeholder="CPF" mt="md" />
      <Button mt="md" type="submit">
        Avançar
      </Button>
    </Form>
  )
}
```


## 3. Hook
```js
import React from 'react'
import { Form, Input, Button, Box } from '@sevenapps/ui'
import * as yup from 'yup'

const schema = yup
  .object({
    name: yup.string().required('nome é obrigatorio'),
    cpf: yup.string().required('cpf é obrigatorio'),
  })
  .required()

export const App = () => {
  const { handleSubmit, control } = useForm({
    resolver: yupResolver(schema),
  })

  const onSubmit = (data) => console.log(data)

  return (
    <Box>
      <Input
        control={control}
        placeholder="nome"
        name="name"
        onChange={(txt) => console.log(txt)}
      />
      <Input
        control={control}
        name="cpf"
        mask="BRL_CPF"
        placeholder="CPF"
        mt="md"
      />
      <Button mt="md" onPress={handleSubmit(onSubmit)}>
        Avançar
      </Button>
    </Box>
  )
}

```

