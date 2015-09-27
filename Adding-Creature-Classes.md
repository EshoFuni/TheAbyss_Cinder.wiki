### How to add creature classes\:

1. Make copy of _TACreatureExample.cpp_ and _TACreatureExample.h_ and change file names. Then open the cpp and header file and replace all `TACreatureExample` entries by `YourCreatureName`.


2. In the _CreatureManager.cpp_ add your creature name to the variable `mClasses` in the `CreatureManager` constructor declaration. Like so: <br>

        CreatureManager::CreatureManager(){

            mClasses = {"TACreatureExample", "AGCubus", "YourCreatureName"};
        }


3. Then add your creature constructor to the function _addRandomCreature_ in _CreatureManager.cpp_. 
Like so:

        void CreatureManager::addRandomCreature(){
            int creature = randInt( mClasses.size() );
    
            switch (creature) {
                case 0:
                    mCreatures.push_back( new TACreatureExample() );
                    break;
            
                case 1:
                    mCreatures.push_back( new AGCubus() );
                    break;

                // ADD YOUR CREATURE HERE
                case 2:
                    mCreatures.push_back( new YourCreatureName() );
                    break;

                default:
                    break;
            }
        }


