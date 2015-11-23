Title: Human Body
Specification: Create suite of 6 classes to construct a human body, and a 7th tester class that allows a user to simulate the body. There will be 2 main classes, Body and BodyPart, and 4 subclasses, Head, Arm, Leg, and Torso, which will extend BodyPart. The BodyPart class should contain three protected doubles for its weight, strength, and height and a protected boolean broken. The BodyPart class should also contain respective mutator and accessor methods as well as an abstract toString method. The Arm and Leg classes should also have a boolean isLeft to determine which side of the body it’s on. The torso has a boolean isFemale that determines the sex. The toString method should return a String containing the values of private variables and the class that extends BodyPart (e.g. “Arm: left, 5.1 kg, 18.0 in, 50N, not broken”).

The Body class contains BodyPart array with an appropriate amount of body parts of a typical human. The Body class should have several methods to return the cumulative height, weight, and strength of all appropriate body parts; for the height, only one leg, the torso and head are accounted for; for strength, only the legs and arms are accounted for; and for the weight, all body parts are accounted for. There should also be a default body that has a 50/50 shot of constructing a male or female body; the sex will determine the other variables within Body (use national or international averages).

The tester should be able to take input from a user and allow them to set, alter, and get the values in the BodyClass. 

Checklist:
Your app consists of the 6 classes stated above as well as the 7th tester class
The BodyPart class contains the three protected doubles weight, strength, and height
The BodyPart class contains the protected boolean broken and an abstract toString method 
There are accessor and mutator methods for each value
Head, Arm, Leg, and Torso extend BodyPart  
Arm and Leg contain the boolean isLeft
Torso has the boolean isFemale 
The Body class contains a BodyPart array and methods to return the body’s cumulative height, weight, and strength 
Body has a default constructor with a 50/50 of being male or female
