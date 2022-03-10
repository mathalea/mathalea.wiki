Tuto en cours d'écriture. N'hésitez pas à appoter des précisions ou à corriger des erreurs si cela vous semble nécessaire.
# Tests unitaires avec [jest](https://jestjs.io/fr/)
1. Installer jest : `npm install --save-dev jest`
2. Vérifier l'installation : `pnpm jest` (voir la difféence avec `npx jest` )

![vérificationInstallationJest](https://user-images.githubusercontent.com/4147355/157615810-6332c890-2272-4e66-b3dd-f94512496aea.png)

3. Créer un fichier `demo.test.js`
```javascript
test('Test pour la somme', ()=>{
    const a = 2 + 1
    expect(a).toBe(4)
})
```
3. Lancer jest : `pnpm jest`

![testRaté](https://user-images.githubusercontent.com/4147355/157615884-dcb8f9fd-fdcf-4438-a54b-050a29084834.png)

4. Changer `demo.test.js`
```javascript
test('Test pour la somme', ()=>{
    const a = 2 + 2
    expect(a).toBe(4)
})
```
5. Relancer jest : `pnpm jest`

![testRéussi](https://user-images.githubusercontent.com/4147355/157615944-dd845a9d-4692-407f-98e1-04e32f72f8b1.png)

7. Maintenant, testons un module
   * Créer un fichier `monModuleAtester.js`
```javascript
// Les fonctions étant purement fictives, toute ressemblance avec des situations existantes 
// ou ayant existé ne saurait être que fortuite.
const texNombre = (a, b)=>{
    return a + b
}
// Ici le système de modules est celui de node.
// Ce n'est pas celui de ES6 avec la syntaxe import/export
module.exports = texNombre
```
* Changer `demo.test.js`
```javascript
test('Test pour texNombre(0.1,0.2)', ()=>{
        const a = texNombre(0.1, 0.2)
        expect(a).toBe(0.3)
    })
```
8. On peut grouper plusieurs test dans `` grâce à la fonction `describe`
```javascript
describe('Ma suite de tests', ()=>{
   
    test('Test pour la somme de 2 + 2', ()=>{
        const a = 2 + 2
        expect(a).toBe(4)
    })
    test('Test pour texNombre(0.1 + 0.2)', ()=>{
        const a = texNombre(0.1, 0.2)
        expect(a).toBe(0.3)
    })
})
```
8. Dans ces conditions, `pnpm jest` donne :

![suiteDeTests](https://user-images.githubusercontent.com/4147355/157618331-35dce9a7-120a-4762-9959-0c9186ae9661.png)

)