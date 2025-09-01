# football
football code
import random
import time

def kick():
    directions = ['left', 'center', 'right']
    player_choice = input("Choose your direction to shoot (left, center, right): ").lower()
    goalie_choice = random.choice(directions)

    print("You kick to the", player_choice + "!")
    time.sleep(1)
    print("Goalkeeper dives to the", goalie_choice + "!")
    time.sleep(1)

    if player_choice == goalie_choice:
        print("😢 Saved by the goalkeeper!")
    elif player_choice in directions:
        print("🥅 GOOAAL!")
    else:
        print("⚠️ Invalid direction! Missed!")

def play_game():
    print("Welcome to the Penalty Shootout Game!")
    goals = 0
    for i in range(5):
        print(f"\nPenalty {i+1}")
        kick()
        print("-" * 20)

if __name__ == "__main__":
    play_game()

