# TP 3 - Les formulaires en Symfony

## Étudiant : DEROUICHE Zaid 4GI Groupe F

## Réalisation

1. **Création du FormType**

    - J'ai créé un `ProductType` qui étend `AbstractType`.
    - Les champs du formulaire correspondent aux besoins de la page produit :
        - `quantity` (IntegerType)
        - `color` (ChoiceType)
    - J’ai personnalisé les attributs HTML directement dans le FormType.

2. **Intégration dans le Controller**

    - J’ai créé `ProductController` avec une méthode `index()` qui crée le formulaire `ProductType`.
    - Le formulaire est géré avec `$form->handleRequest($request)` pour capturer les données soumises.
    - Les données du formulaire peuvent être récupérées via `$form->getData()`.

3. **Création de la vue Twig**

    - Dans `index.html.twig`, j’ai remplacé les champs HTML manuels par les helpers Twig :

      ```twig
      {{ form_start(form) }}
      {{ form_row(form.quantity) }}
      {{ form_row(form.color) }}
      <button type="submit" class="btn btn-primary btn-lg">Add to Cart</button>
      {{ form_end(form) }}
      ```

    - Le formulaire est entièrement stylé avec Bootstrap 5.3 pour correspondre au design demandé.

## Résultat

- Le formulaire fonctionne correctement, avec validation automatique via Symfony.
- Les champs HTML sont générés dynamiquement par le FormType.
