# Description: This program allows the user to play rock, paper and scissors with the computer.
# screenshots
![image](https://user-images.githubusercontent.com/60743148/76077579-4ba0f800-5f34-11ea-8606-4dd001b7e086.png)
![image](https://user-images.githubusercontent.com/60743148/76077628-64a9a900-5f34-11ea-9e1a-385d9f9be384.png)
![image](https://user-images.githubusercontent.com/60743148/76077666-79863c80-5f34-11ea-8785-126815480ec6.png)
![image](https://user-images.githubusercontent.com/60743148/76077694-8b67df80-5f34-11ea-83ff-8650e69a5024.png)
# Use case diagram
![image](https://user-images.githubusercontent.com/60743148/76080626-9aea2700-5f3a-11ea-8806-aee912e9704a.png)
# Class diagram
![image](https://user-images.githubusercontent.com/60743148/76080674-b35a4180-5f3a-11ea-8a82-e67808e9b833.png)
# Test Plan
Test	 	    Data          	           Expected              Actual	                  Comment

Draw	Player = Rock, Computer = Rock	           Draw	                 Draw	                    OK

Win	Player = Paper, Computer = Rock        	   Win	                 Win	                    OK

Lose	Player = Scissors, Computer = Rock	   Lose	                 Lose	                    OK

Draw	Player = Paper, Computer = Paper	   Draw	                  Draw	                    OK

Win	Player = Scissors, Computer = Paper	   Win	                  Win	                    OK

Lose	Player = Rock, Computer = Paper	           Lose	                  Lose	                    OK

Draw	Player = Scissors, Computer = Scissors	   Draw	                  Draw	                    OK

Win	Player = Rock, Computer = Scissors	   Win	                  Win	                    OK

Lose	Player = Paper, Computer = Scissors	   Lose	                  Lose	                    OK



