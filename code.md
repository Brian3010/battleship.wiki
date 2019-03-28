using System;
{
public class Battleships
{

const int seasize = 10;
const int EMPTY_SEA = 0, ATTACKED = 1, BATTLESHIP = 2, CRUISER = 3, SUBMARINE = 4, ROWINGBOAT = 5;
static int[,] sea = new int[seasize, seasize];
static void clearsea()
{
//Clears the sea to empty
for (int x = 0; x < 10; x++)
{
for (int y = 0; y < 10; y++)
{
sea[x, y] = 0;
}
}

}
static void drawsea()
{
//Draws the sea on the users screen
for (int x = 0; x < 10; x++)
{
for (int y = 0; y < 10; y++)
{
Console.Write(sea[x, y]);
} Console.WriteLine("");
}

}
static void placeships()
{
//Places ships in the sea
sea[0, 5] = BATTLESHIP;

sea[2, 7] = BATTLESHIP;

sea[0, 0] = CRUISER;

sea[2, 0] = CRUISER;

sea[4, 3] = CRUISER;

sea[5, 6] = SUBMARINE;

sea[8, 8] = ROWINGBOAT;
}

static void Main()
{
clearsea();
placeships();
drawsea();
Console.ReadLine();
}
}

}