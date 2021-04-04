# Table of contents
---
*  [Description of problem](#paragraph1)
*  [System requirements](#paragraph2)
*  [Usage of API's](#paragraph3)
*  [Organization of work](#paragraph4)

## Description of problem <a name="paragraph1"></a>
Have you ever thought about the right amount of nutrients you need to get everyday but you were too scared to start counting them as there are a lot of different products with different numbers of calories, fats, proteins and carbohydrates? We know that this process is too complicated and requires a lot of time, power and willingness to find out the correct information. Moreover, what do you need to eat to get the daily need of all of these nutrients without forgetting about, let's say, proteins? It seems unbearably hard to find the right recipes for every day based on your daily needs of nutrients, finding appropriate food for you may take more of your health than you will get from this food. That's why we are here to help you to save your time and be healthy without being sick of all that mess you need to encounter while finding recipes and counting nutrients!
After that you may ask us what is the matter with *right nutrition*? Good nutrition can:
* Reduce risk of some diseases, including heart disease, diabetes and some cancers
* Improve your ability to fight off illnesses
* Support your mental well-being
* Delay the onset of ageing
* Maintain a healthy weight

Using CS in this research will improve the accuracy of data generated uniquely for every user. We are so inspired that we can help people feel better even today with our web-application!
We are going to use data about nutrition of different products and data-base of recipes. Our user will have an opportunity to find out the information about his daily need of nutrients (we will ask him to input basic information about him/her during registration), to ask for a menu on one day (based on his/her personal daily need) and to enter the food he/she ate during the day in order to count the nutrients in it.

---

## System requirements <a name="paragraph2"></a>
### Project Sponsors
* Darya Kuzmina
* Alina Muliak
* Hlib Solodzhuk
* Andrii Zabulskyi
* Yaroslav Moskalyk

### Business Need
* Facilitate calculation of right amount of nutrients and calories
* Provide user with access to the information about the healthy diet, customized according to his physical parameters and lifestyle

### Business Requirements
* Provide user with personalized calories and nutrients intake calculator
* Design varied menu containing necessary nutrients in recommended quantity
* Adapt menu to user's food preferences

### Business Value
* Improvement of user health 

### Special Issues or Constraints
* Deadline - 17/05/2021
* Slight difference in nutrients content in modifications of the same product

---

## Usage of API's <a name="paragraph3"></a>
We will use:
* data-base of recipes (json files) 
* API in order to get the data about nutrients in each product from [[https://fdc.nal.usda.gov/]]. The interaction with API you may see in the glibesyck's branch in *examples/example_food_nutrients.py*. From this API we can get information about nutrients in a wide range of food, even branded. We will use information about food which has dataType set to 'Survey (FNDDS)' as it contains average info about nutrients in 100 grams of this product. There are a lot of nutrients we can get info about, we will pay attention to the most important ones: proteins, lipids (fats), carbohydrates and energy (in next versions of program, more complicated but more accurate, we can also count minerals such as calcium or iron).
* API in order to get some random recipes from [[https://www.themealdb.com/api.php]]. The interaction with API you may see in the glibesyck's branch in *examples/example_recipe.py*. From this API we can get a lot of different recipes with following categories to include in search: area (for example, French), type (for example, Breakfast), main ingredient (for example, potato), name of meal (for example, Mediterranean Pasta Salad). We can also generate a random meal. In the description of each meal there is an instruction how to cook it and list of ingredients and their measure.

## Organization of work <a name="paragraph4"></a>

As this project requires quite a lot of time and efforts our team has decided to meet of/on-line every three days to discuss what are our next steps. Each part of the project has one week to be completed. We've decided to divide work and do it on separate branches in order to merge only the result files with the main branch. We think that this kind of work will help us to work on different parts of this project without interrupting each other's work. 
These are our branches and their owners: 

* glibesyk - Hlib Solodzhuk;
* ivddorrka - Darya Kuzmina;
* archy - Yaroslav Moskalyk;
* aline - Alina Muliak;
* andrii - Andrii Zabulskyi

After each collaborator ends his/her work he/she creates a pull request so that we'll be able to merge the completed work to the main branch 