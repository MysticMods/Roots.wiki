Targets: (in no particular order)

1. Implementation of deferred registry or Registrate
2. Standard implementation for crops (cf. Aubergine)
3. Tool material &c for Living tools
*   a. Terrastone tools
*   b. Runic tools
*   c. Runed obsidial tools
4. Right-click functionality for knives that strips bark, with left click breaking for bark + stripped log
5. Reimplement everything (including Moss Configuration) as a JSON recipe
*   a. Animal Harvest
*   b. Apothecary Pouch recipe (custom IRecipe)
*   c. Bark Recipe
*   d. Fey Crafting Recipe
*   e. Flower Recipe
*   f. Mortar Recipe
*   *   i. Spell Recipe
*   g. Pacifist Entry
*   h. Pyre Crafting Recipe
*   i. Runic Carving Recipe (I'm not sure how we want to progress with this)
*   j. Runic Shearing Recipes (including entity)
*   k. Transmutation Recipe
6. Reimplement potions
7. Reimplement particles
8. Reimplement network packets (but let's just have 1 packet for particles and the value passed in determines what type of particle)
9. Reimplement grove stones
10. Implement EntityType for relevant entities
11. Confirm implementation of unending bowl works as a fluid source
12. Decide on an implementation for storing grove "points"
13. Reimplement configuration -> find a way for easier client-side configuration (Xaero's?)
14. Reimplement containers
15. Reimplement screens
16. Recipe serializers
17. Replace Herb in the HerbRegistry with a HerbItem and use that as reference
18. Data generation
19. JEI integration
20. JER integration
21. Reimplement ritual information as a recipe
22. New Staff GUI
23. Wildwood Tree generation
24. Core mod functionality, setup, etc
25. Reimplement Living Arrow
26. Reimplement the lifetime of the ritual entities, and tick the lifetime in the base ritual entity
27. Confirm that spell entities (boosts, fire jets, etc) work properly
28. Ensure we're using EntityType.create instead of directly instantiating things
29. Reimplement runic soil so the effects are more balanced
30. Potentially reimplement tile entities (especially activation functions); extract important aspects and less "flowing cascades of if/else statements"
31. Reimplement functionality of Light Drifter
32. Work out how to properly implement block Ray Tracing
33. Reimplement or rework modules and module interaction