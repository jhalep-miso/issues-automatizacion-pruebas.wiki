Descubre los 20 escenarios de pruebas que hemos desarrollado para garantizar la calidad y el rendimiento de nuestro sistema. 

### Post
* Crear una publicación y cambiar su acceso a "Members only", luego verificar que se muestra un banner indicando que la publicación es exclusiva para suscriptores
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and update the access to Members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created post access to "Members only"
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$name_1" and a banner with text "This post is for subscribers only"
```

* Crear una publicación y cambiar su acceso a "Paid-members only", luego verificar que se muestra un banner indicando que la publicación es exclusiva para suscriptores pagos.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and update the access to Paid-members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created post access to "Paid-members only"
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$name_1" and a banner with text "This post is for paying subscribers only"
```
* Crear una publicación, cambiar su URL y verificar que la nueva URL funciona mientras que la antigua muestra un error 404.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and change the url to then verify it is being changed and the old url is no longer valid
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I update the post url to the slug of "$name_3"
    And I wait for 2 seconds
    And I navigate to the created post
    Then I should see the post title "$$name_1" and content "$$name_2"
    And I wait for 2 seconds
    And I navigate to the old post url
    And I should see a "Page not found" error and an error code 404
```
* Crear una publicación y actualizarla con inyección de código para verificar los cambios.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and update it with code injection and verify the changes
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I update the created post code injection with a "h1" element with id "$name_3" and text "$name_4"
    And I wait for 2 seconds
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$name_1" and content "$$name_2"
    And I should see the post with a "h1" element with id "$$name_3" and text "$$name_4"
```
* Crear una publicación y luego despublicarla, lo que debería impedir verla.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and unpublish it should not allow to see it
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    And I should see the post title "$$name_1" and content "$$name_2"
    When I unpublish the created post
    And I wait for 2 seconds
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see a "Page not found" error and an error code 404
```



* Crear una publicación y luego eliminarla, lo que no debería permitir verla.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and delete it should not allow to see it
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    And I should see the post title "$$name_1" and content "$$name_2"
    When I delete the created post
    And I wait for 2 seconds
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see a "Page not found" error and an error code 404
    And I navigate to the list of posts
    And I should not see the post in the list of posts
```

* Crear una publicación y luego actualizar el título y el contenido, verificando los cambios.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and update the title and content and verify the changes
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    And I should see the post title "$$name_1" and content "$$name_2"
    When I update the created post with title "$name_3" and content "$name_4"
    And I wait for 2 seconds
    And I navigate to the created post
    And I wait for 2 seconds
    Then I should see the post title "$$name_2" and content "$$name_4"
```

* Crear una publicación y luego actualizar el título y el contenido, para luego restaurar a la última versión publicada.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a post and update the title and content and then restore to the last published version
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    And I should see the post title "$$name_1" and content "$$name_2"
    And I update the created post with title "$name_3" and content "$name_4"
    And I wait for 2 seconds
    And I navigate to the created post
    And I wait for 2 seconds
    And I should see the post title "$$name_2" and content "$$name_4"
    When I restore the post to the last publised version
    Then I should see the post title "$$name_1" and content "$$name_2"
```

### Members
* Crear un nuevo miembro y verificar que se visualice correctamente su información en la lista de miembros.
```gherkin
Feature: Create and view members

  @user1 @web
  Scenario: Create a member and display it on the members list
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I navigate to the members list
    When I create a new member with name "$name1" and email "$email"
    And I wait for 2 seconds
    And I navigate to the members list
    Then I should see the member with name "$$name_1" and email "$$email"
    When I navigate to the created member
    And I wait for 2 seconds
    Then I should see the detailed information of the created member.
```
* Editar un miembro creado con datos válidos y verificar que se visualicen los cambios hechos.
```gherkin
Feature: Edit and view members

  @user1 @web
  Scenario: Edit a member and view their updated information on the members list
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I navigate to the members list
    And I create a new member with name "$name1" and email "$email"
    And I wait for 2 seconds
    And I navigate to the members list
    And I navigate to the created member
    When I edit the member name with empty string
    And I wait for 2 seconds
    And I navigate to the members list
    Then I should see the member without name and email "$$email"
    When I navigate to the created member
    And I edit the member with name "$name_1" and email "$email"
    And I wait for 2 seconds
    And I navigate to the members list
    Then I should see the member with name "$$name_1" and email "$$email"
```
* Editar un miembro desde el link de _Impersonate_.
```gherkin
Feature: Edit and view members

  @user1 @web
  Scenario: Edit a member from the Impersonate link
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I navigate to the members list
    And I create a new member with name "$name_1" and email "$email"
    And I wait for 2 seconds
    And I get the Impersonate link
    When I copy link
    And I wait for 2 seconds
    And I navigate to the Impersonate link in another tab
    And I edit member with name "$name_2" from Impersonate link
    And I wait for 2 seconds
    And I return and refresh the memebers list in the administration panel
    Then I should see the member without name "$$name_2" and email "$$email"
```
* Eliminar un miembro y verificar que se restringe su ingreso posteriormente.
```gherkin
Feature: Delete member
  @user1 @web
  Scenario: Delete a member and verify that their access is restricted afterwards
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I navigate to the members list
    And I create a new member with name "$name_1" and email "$email"
    And I wait for 2 seconds
    And I get the Impersonate link
    And I copy link
    And I wait for 2 seconds
    When I select delete member option
    And I confirm delete memeber
    And I wait for 2 seconds
    And I navigate to the Impersonate link in another tab
    Then I should see a message error which say Could not sign in. Login link expired
```
* Escenario


### Tags
* Crear 4 posts con un mismo tag, y validar que al filtrar por tag aparezcan los mismos 4 posts creados (**Funcionalidades**: login, crear post, crear tag, listar tags, filtrar post por tags)
```gherkin
Feature: Create multiple Post with the same Tag

  @user1 @web
  Scenario: Create 4 posts with the same tag and validate that the same 4 posts are listed when filtering by tag
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$name_3"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I navigate to the tag list
    And I should see a tag with name "$$name_3" mentioning that it has "4 Posts" associated with said tag
    When I click on the "4 Posts" link
    And I wait for 2 seconds
    Then I should see a the 4 Posts that I created initially with their respective titles
```
* Crear un tag y luego asociarla con 4 posts distintos. Validar que estos posts aparezcan al filtrar por el tag (**Funcionalidades**: login, crear post, crear tag, listar tags, filtrar post por tags)

```gherkin
Feature: Create a tag and associate it with multiple posts 

  @user1 @web
  Scenario: Create a tag, and then associate 4 posts with the same tag. Validate that the same 4 posts are listed when filtering by tag
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new tag with label "$name_3"
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$$name_3"
    And I wait for 2 seconds
    And I navigate to the tag list
    And I should see a tag with name "$$name_3" mentioning that it has "4 Posts" associated with said tag
    When I click on the "4 Posts" link
    And I wait for 2 seconds
    Then I should see a the 4 Posts that I created initially with their respective titles
```
* La edición de un tag dentro de un post debería verse reflejado en el listado de posts (**Funcionalidades**: login, crear post, editar post, listar tags, filtrar post por tags)
```gherkin
Feature: Edit a tag from a post

  @user1 @web
  Scenario: If we replace the tag of an exisiting post by another one, the change should be reflected when listing the posts
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$name_3"
    And I wait for 2 seconds
    And I navigate to the tag list
    And I wait for 2 seconds
    And I should see a tag with name "$$name_3" mentioning that it has "1 Posts" associated with said tag
    And I wait for 2 seconds
    And I edit the previously created post, replacing the tag "$$name_3" by a new tag "$name_4"
    And I wait for 2 seconds
    And I navigate to the tag list
    And I should see a tag with name "$$name_4" mentioning that it has "1 Posts" associated with said tag, and I should see another tag with name "$$name_3" mentioning that it has "0 Posts" associated with it
    When I click on the "1 Posts" link
    And I wait for 2 seconds
    Then I should see a the Posts that I edited previously
```

* Al crear un post con un tag, y luego borrar el tag desde el listado de tags, debería actualizarse la información del post, mostrando que no tiene tags asociados (**Funcionalidades**: login, crear post, borrar tags, listar posts, ver el detalle de un post)
```gherkin
Feature: Delete tags of a post

  @user1 @web
  Scenario: If we create a post with a tag, and then delete said tag from the list of tags, we should see that the post information got updated, showing that it has no tags
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$name_3"
    And I wait for 2 seconds
    And I navigate to the tag list
    And I wait for 2 seconds
    And I should see a tag with name "$$name_3" mentioning that it has "1 Posts" associated with said tag
    And I delete the tag with name "$$name_3"
    And I wait for 2 seconds
    And I navigate to the post lists
    When I click on the post with title "$$name_1"
    And I wait for 2 seconds
    Then I should see that the post has no tags
```
* Al crear un post con un tag, y luego editar el nombre del tag desde la vista del listado de tags, debería actualizarse la información del post, mostrando el nuevo nombre del tag (**Funcionalidades**: login, crear post, editar tags, listar posts, ver el detalle de un post)
```gherkin
Feature: Edit the tags of a post

  @user1 @web
  Scenario: If we create a post with a tag, and then edit the name said tag from the list of tags, we should see that the post information got updated, showing that the new tag name on its tag list
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new post with title "$name_1", content "$name_2" and tag "$name_3"
    And I wait for 2 seconds
    And I navigate to the tag list
    And I wait for 2 seconds
    And I should see a tag with name "$$name_3" mentioning that it has "1 Posts" associated with said tag
    And I edit the tag's name with another one "$name_4"
    And I wait for 2 seconds
    And I navigate to the post lists
    When I click on the post with title "$$name_1"
    And I wait for 2 seconds
    Then I should see a that the post has a tag with name "$$nane_4"
```

## Page

* Crear una página y cambiar su acceso a "Members only", luego verificar que se muestra un banner indicando que la publicación es exclusiva para suscriptores
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a post and update the access to Members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created page
    When I wait for 2 seconds
    And I update the created page access to "Members only"
    And I navigate to the created page
    And I wait for 2 seconds
    Then I should see the post title "$$name_1" and a banner with text "This page is for subscribers only"
```

* Crear una página y cambiar su acceso a "Paid-members only", luego verificar que se muestra un banner indicando que la publicación es exclusiva para suscriptores pagos.
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a post and update the access to Paid-members Only and verify the banner message
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I wait for 2 seconds
    And I update the created page access to "Paid-members only"
    And I navigate to the created page
    And I wait for 2 seconds
    Then I should see the post title "$$name_1" and a banner with text "This page is for paying subscribers only"
```

* Crear una page, cambiar su URL y verificar que la nueva URL funciona mientras que la antigua muestra un error 404.
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a page and change the url to then verify it is being changed and the old url is no longer valid
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created page
    When I update the page url to the slug of "$name_3"
    And I wait for 2 seconds
    And I navigate to the created page
    Then I should see the page title "$$name_1" and content "$$name_2"
    And I wait for 2 seconds
    And I navigate to the old post url
    And I should see a "Page not found" error and an error code 404
```
* Crear una página y actualizarla con inyección de código para verificar los cambios.
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a post and update it with code injection and verify the changes
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created post
    When I update the created post code injection with a "h1" element with id "$name_3" and text "$name_4"
    And I wait for 2 seconds
    And I navigate to the created page
    And I wait for 2 seconds
    Then I should see the page title "$$name_1" and content "$$name_2"
    And I should see the page with a "h1" element with id "$$name_3" and text "$$name_4"
```
* Crear una página y luego darla de baja, lo que debería impedir verla.
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a page and unpublish it should not allow to see it
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created page
    And I should see the page title "$$name_1" and content "$$name_2"
    When I unpublish the created page
    And I wait for 2 seconds
    And I navigate to the created page
    And I wait for 2 seconds
    Then I should see a "Page not found" error and an error code 404
```

* Crear una página y luego eliminarla, lo que no debería permitir verla.
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a page and delete it should not allow to see it
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created page
    And I should see the page title "$$name_1" and content "$$name_2"
    When I delete the created page
    And I wait for 2 seconds
    And I navigate to the created page
    And I wait for 2 seconds
    Then I should see a "Page not found" error and an error code 404
    And I navigate to the list of pages
    And I should not see the page in the list of pages
```

* Crear una página y luego actualizar el título y el contenido, verificando los cambios.
```gherkin
Feature: Create and update Page

  @user1 @web
  Scenario: Create a page and update the title and content and verify the changes
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created page
    And I should see the page title "$$name_1" and content "$$name_2"
    When I update the created page with title "$name_3" and content "$name_4"
    And I wait for 2 seconds
    And I navigate to the created page
    And I wait for 2 seconds
    Then I should see the page title "$$name_2" and content "$$name_4"
```

* Crear una página y luego actualizar el título y el contenido, para luego restaurar a la última versión publicada.
```gherkin
Feature: Create and update Posts

  @user1 @web
  Scenario: Create a page and update the title and content and then restore to the last published version
    Given I Login with "<EMAIL>" and "<PASSWORD>"
    And I wait for 2 seconds
    And I create a new page with title "$name_1" and content "$name_2"
    And I wait for 2 seconds
    And I navigate to the created page
    And I should see the post title "$$name_1" and content "$$name_2"
    And I update the created post with title "$name_3" and content "$name_4"
    And I wait for 2 seconds
    And I navigate to the created page
    And I wait for 2 seconds
    And I should see the page title "$$name_2" and content "$$name_4"
    When I restore the page to the last publised version
    Then I should see the page title "$$name_1" and content "$$name_2"
```

