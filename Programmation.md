Langage de programmation
========================
[Cours Labri Julien Allali C++](https://www.labri.fr/perso/allali/?page_id=191)

Création du Behavior
====================


Mise en place
=============
Dans SSL/src/ai/manager/manual.cpp,

`
registerStrategy("Nom du Behavior sur le Viewer",std::shared_ptr<strategy::Strategy>(new strategy::FromRobotBehavior([&](double time, double dt) {robot_behavior::EmplacementBehavior::ClasseDuBehavior* variableBehavior = new robot_behavior::EmplacementBehavior::ConstructeurBehavior();
	variableBehavior->fonctionBehaviorPrincipale(true);
	return std::shared_ptr<robot_behavior::RobotBehavior>(variableBehavior);
},
false  // we don't want to define a goal here !
)));
`

Test
====

