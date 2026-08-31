# A room component that spawns enemies and signals when the room has been cleared.

Each room entity carries an EnemyManagerComponent, which spawns enemies in the room on start, keeps a count of how many are alive and fires a "roomCleared" event when all enemies are dead. 

On create(), spawnBombEnemies places a random number of enemies between 10 and 19 on random tiles. Each enemy is passed to track(), which increments the liveEnemies counter and calls onEnemyDefeated() on the enemie's "entityDied" event. As enemies die, the counter decrements and triggers "roomCleared" on the room when no live enemies remain. 