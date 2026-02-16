import pygame
import sys

pygame.init()

# Screen
WIDTH, HEIGHT = 900, 500
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Multiverse Portal Game")

clock = pygame.time.Clock()
FPS = 60

# Colors
BLUE_WORLD = (120, 180, 255)
RED_WORLD = (255, 120, 120)
BLACK = (30, 30, 30)
GREEN = (0, 200, 0)

# Player
player = pygame.Rect(100, 300, 40, 50)
velocity_y = 0
gravity = 0.5
jump_strength = -10
speed = 5
on_ground = False

# Goal
goal = pygame.Rect(820, 100, 40, 40)

# Platforms for each world
blue_platforms = [
    pygame.Rect(0, 450, 900, 50),
    pygame.Rect(200, 350, 200, 20),
    pygame.Rect(500, 250, 200, 20),
]

red_platforms = [
    pygame.Rect(0, 450, 900, 50),
    pygame.Rect(350, 300, 200, 20),
    pygame.Rect(650, 180, 200, 20),
]

current_world = "blue"

running = True
while running:
    clock.tick(FPS)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        # Switch world
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE:
                if current_world == "blue":
                    current_world = "red"
                else:
                    current_world = "blue"

    keys = pygame.key.get_pressed()

    # Movement
    if keys[pygame.K_LEFT]:
        player.x -= speed
    if keys[pygame.K_RIGHT]:
        player.x += speed

    # Jump
    if keys[pygame.K_UP] and on_ground:
        velocity_y = jump_strength
        on_ground = False

    # Apply gravity
    velocity_y += gravity
    player.y += velocity_y

    # Platform collision
    on_ground = False
    platforms = blue_platforms if current_world == "blue" else red_platforms

    for platform in platforms:
        if player.colliderect(platform) and velocity_y > 0:
            player.bottom = platform.top
            velocity_y = 0
            on_ground = True

    # Check win
    if player.colliderect(goal):
        print("You Reached The Goal!")
        pygame.quit()
        sys.exit()

    # Draw world
    if current_world == "blue":
        screen.fill(BLUE_WORLD)
    else:
        screen.fill(RED_WORLD)

    # Draw platforms
    for platform in platforms:
        pygame.draw.rect(screen, BLACK, platform)

    # Draw player & goal
    pygame.draw.rect(screen, (0, 0, 0), player)
    pygame.draw.rect(screen, GREEN, goal)

    pygame.display.flip()

pygame.quit()
