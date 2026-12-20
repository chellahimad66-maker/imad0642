import pygame
import random

pygame.init()

screen = pygame.display.set_mode((800, 600))
pygame.display.setcaption("Racing Game")

clock = pygame.time.Clock()

cars = [[random.randint(50, 750), 100] for _ in range(3)]

speed = 5
running = True

while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    screen.fill((0, 0, 0))

    for car in cars:
        pygame.draw.rect(screen, "orange", (*car, 50, 30))
        car[1] = (car[1] + speed) % 600

    pygame.display.flip()
    clock.tick(60)

pygame.quit()