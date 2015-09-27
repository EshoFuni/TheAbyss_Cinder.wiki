**How to add creature classes: **

1. Make copy of TACreatureExample.cpp and TACreatureExample.h and change file names. Then open the cpp and header file and replace all "TACreatureExample" entries by "YourCreatureName"

2. In the CreatureManager.cpp add your creature name to the variable 'mClasses' in the CreatureManager constructor declaration. Like so:
`CreatureManager::CreatureManager(){
    mClasses = {"TACreatureExample", "AGCubus", "YourCreatureName"};
}
`
3. Then add your creature constructor to the function 'addRandomCreature' in CreatureManager.cpp. Like so:
`void CreatureManager::addRandomCreature(){
    int creature = randInt( mClasses.size() );
    
    switch (creature) {
        case 0:
            mCreatures.push_back( new TACreatureExample() );
            break;
        case 1:
            mCreatures.push_back( new AGCubus() );
        //ENTER YOUR CREATURE HERE:
        case 2:
            mCreatures.push_back( new YourCreatureName() );

        default:
            break;
    }
}
`