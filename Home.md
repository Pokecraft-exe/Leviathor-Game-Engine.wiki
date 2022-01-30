Creating a game in D is simple now! all you need is here! in Leviathor Game Engine making a game is easy, simple and powerful!!! 2D? you can! 3D? you can too 4D? NO, YOU CAN'T !!!

First, you need to include the Leviathor Game Engine in your project, all is in ONE file. LGE (Leviathor Game Engine) is made with DGame, we don't make a profit with this project it is a simpler way to use DGame with other functions included to make the hard work of game making easier.

Then, HOW TO MAKE A GAME IN D???

```D
// here is your main code
import LGE

int main_game() {
    //first execution code here
}

int on_user_update(uint time){ // this function will be iterated
    writeln(time); // will write the elapsed time at each iteration
   // game code here
}

void main(){
    GameEngine LGE;
    while(LGE.Windows.Quit != 1) {
        on_user_update(LGE.nextTick())
    }

}```