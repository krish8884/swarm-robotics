# swarm-robotics
import cyberpi
import mbot2
import mbuild
import time
import random

while True:
    distance = mbuild.ultrasonic2.get(1)

    if distance < 20:
        mbot2.backward(5)
        cyberpi.led.on(255, 0, 0, "all")  # All red
        cyberpi.audio.play_tone(1000, 1)      
        
        # RANDOM TURN: Choose random direction and angle
        turn_direction = random.choice(["left", "right"])
        turn_angle = random.randint(0, 90)  # Random angle between 0-90 degrees
        
        if turn_direction == "left":
            mbot2.turn_left(90)
        else:
            mbot2.turn_right(90)
            time.sleep(turn_angle * 0.01)  # Turn for time based on angle
        
    else:
        cyberpi.led.on(0, 255, 0, "all")  # All green
        mbot2.forward(70)
    
    time.sleep(0.1)
