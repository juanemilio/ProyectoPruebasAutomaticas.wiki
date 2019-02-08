# Objetivos

Realizas diferentes pruebas E2E a la apliación RPG Habitica.

# Plan de pruebas

Probar un login fallido
Probar registro de usuario
Probar un login exitoso

# Descripción
Habitica es una app RPG que permite gestionar tareas…..

Para el desarrollo de las pruebas se selecciona como herramienta CYPRESS que es……….. 

# Desarrollo de las pruebas.
Las pruebas son ejecutadas con Cypress desde un esntorno Linux – Ubuntu 18.04, se crean los scripts y se analizan los resultados de cada uno

Scripts:

**1. Login fallido**

`describe('Login Fallido Habitica', function() {
    it('Login Fallido Habitica', function() {
      cy.visit('https://habitica.com/static/home')
      cy.contains('Entrar').click()   

      cy.get('#login-form').find('input[id=usernameInput]').click().type("juanemilio138@gmail.com")
      cy.get('#login-form').find('input[id=passwordInput]').click().type("1234")
      cy.contains('Entrar').click()          
    })
})
`

**2. Registro de nueva cuenta**

`describe('Registro Habitica', function() {
    it('Registro Habitica', function() {
      cy.visit('https://habitica.com/static/home')
      

       cy.get('.form').find('input[id=usernameInput]').click().type("pruebaset2")
       cy.get('.form').find('input[type=email]').click().type("juanemilio138@gmail.com")
       cy.get('.form').find('input[placeholder=Contraseña]').click().type("pruebas1234")
       cy.get('.form').find('input[placeholder="Confirma contraseña."]').click().type("pruebas1234")
       cy.contains('Regístrate').click()         

           
    })
})
`

**3. Login exitoso**

`
describe('Login correcto Habitica', function() {
    it('Login correcto Habitica', function() {
      cy.visit('https://habitica.com/static/home')
      cy.contains('Entrar').click()   

      cy.get('#login-form').find('input[id=usernameInput]').click().type("pruebaset2")
      cy.get('#login-form').find('input[id=passwordInput]').click().type("pruebas1234")
      cy.contains('Entrar').click()          
    })
})
`
