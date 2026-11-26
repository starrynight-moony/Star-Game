# Star-Game
"""
=============================================================================
LITTLE HEAVEN: COSY FANTASY VILLAGE
Complete 2D Python Game using Pygame (Compatible with pygame-ce)
Suitable for BTEC Level 3 Computing (Unit 14: Games Development)
=============================================================================
Controls:
- Arrow Keys / WASD : Move character
- Left Mouse Click  : Optional mouse movement mode (accessibility)
- Escape            : Pause game / Exit Shop
- Enter             : Start game / Advance level
- '1', '2', '3'     : Select specific level on Main Menu AFTER completing game
- 'E'               : Open/Close Shop
- 'R'               : Restart (on Game Over/Victory/Pause)
- 'M'               : Return to Main Menu (on Pause/Game Over/Victory)
=============================================================================
"""

import pygame
import random
import math
import sys
import os

# =============================================================================
# ASSET CONFIGURATION & PATHS
# =============================================================================
BASE_DIR = r"C:\Users\25009589\OneDrive - West Herts College\Units\Unit 14\A2\Game Assets"

BG_IMAGE_PATH = os.path.join(BASE_DIR, "twilight-village-completed background.png")
ENEMY_IMAGE_PATH = os.path.join(BASE_DIR, "enemy.png")


# =============================================================================
# 1. COLLECTIBLES MODULE (Stars Placed on Paths)
# =============================================================================
class Star(pygame.sprite.Sprite):
    """Represents glowing collectible stars aligned along map pathways."""
    def __init__(self, x, y):
        super().__init__()
        self.image = pygame.Surface((30, 30), pygame.SRCALPHA)

        points = [
            (15, 2), (19, 11), (28, 12), (21, 18),
            (23, 27), (15, 22), (7, 27), (9, 18),
            (2, 12), (11, 11)
        ]
        pygame.draw.polygon(self.image, (255, 223, 0), points)
        self.original_image = self.image.copy()
        self.rect = self.image.get_rect(topleft=(x, y))
        self.anim_offset = math.radians(x * y)

    def update(self):
        """Creates a smooth glowing/pulsing animation effect."""
        scale = 1.0 + 0.15 * math.sin(pygame.time.get_ticks() * 0.008 + self.anim_offset)
        size = int(30 * scale)
        center = self.rect.center
        scaled_surf = pygame.transform.smoothscale(self.original_image, (max(10, size), max(10, size)))
        self.image = scaled_surf
        self.rect = self.image.get_rect(center=center)


# =============================================================================
# 2. ENEMIES MODULE (Custom Enemy Sprite with Fallback)
# =============================================================================
class Enemy(pygame.sprite.Sprite):
    """Represents roaming enemy villagers that deduct lives on collision."""
    def __init__(self, x, y, level_difficulty=1):
        super().__init__()

        try:
            raw_img = pygame.image.load(ENEMY_IMAGE_PATH).convert_alpha()
            self.image = pygame.transform.smoothscale(raw_img, (40, 40))
        except Exception:
            self.image = pygame.Surface((35, 35), pygame.SRCALPHA)
            pygame.draw.circle(self.image, (200, 50, 100), (17, 17), 17)
            pygame.draw.rect(self.image, (240, 220, 180), (12, 17, 10, 18))

        self.rect = self.image.get_rect(topleft=(x, y))

        base_speed = 2.0
        self.speed = base_speed + (level_difficulty * 0.8)
        self.direction = random.choice([(1, 0), (-1, 0), (0, 1), (0, -1)])
        self.change_dir_timer = random.randint(60, 120)

    def update(self, screen_width, screen_height):
        """Handles random patrol movement and screen boundary reflection."""
        self.change_dir_timer -= 1
        if self.change_dir_timer <= 0:
            self.direction = random.choice([
                (1, 0), (-1, 0), (0, 1), (0, -1), (0.7, 0.7), (-0.7, -0.7)
            ])
            self.change_dir_timer = random.randint(60, 150)

        self.rect.x += int(self.direction[0] * self.speed)
        self.rect.y += int(self.direction[1] * self.speed)

        if self.rect.left < 20 or self.rect.right > screen_width - 20:
            self.direction = (-self.direction[0], self.direction[1])
        if self.rect.top < 90 or self.rect.bottom > screen_height - 20:
            self.direction = (self.direction[0], -self.direction[1])

        self.rect.clamp_ip(pygame.Rect(20, 90, screen_width - 40, screen_height - 110))


# =============================================================================
# 3. PLAYER MODULE (Controls, Movement & Invulnerability)
# =============================================================================
class Player(pygame.sprite.Sprite):
    """Manages player state, keyboard/mouse controls, score, currency, and invulnerability."""
    def __init__(self, x, y, lives=3, score=0, currency=0):
        super().__init__()
        self.image = pygame.Surface((40, 40), pygame.SRCALPHA)
        pygame.draw.circle(self.image, (100, 200, 255), (20, 20), 20)
        pygame.draw.circle(self.image, (255, 255, 255), (14, 15), 5)
        pygame.draw.circle(self.image, (255, 255, 255), (26, 15), 5)

        self.rect = self.image.get_rect(topleft=(x, y))
        self.speed = 5
        self.lives = lives
        self.score = score
        self.currency = currency

        self.invulnerable = False
        self.invulnerable_timer = 0.0
        self.invulnerability_duration = 2.0
        self.flash_timer = 0.0

    def update(self, dt, keys, mouse_pos, mouse_pressed, screen_width, screen_height):
        """Processes movement inputs and handles the invulnerability flashing timer."""
        if self.invulnerable:
            self.invulnerable_timer -= dt
            self.flash_timer += dt
            if self.invulnerable_timer <= 0:
                self.invulnerable = False
                self.image.set_alpha(255)
            else:
                if int(self.flash_timer * 10) % 2 == 0:
                    self.image.set_alpha(100)
                else:
                    self.image.set_alpha(255)

        dx, dy = 0, 0

        if keys[pygame.K_LEFT] or keys[pygame.K_a]:
            dx -= 1
        if keys[pygame.K_RIGHT] or keys[pygame.K_d]:
            dx += 1
        if keys[pygame.K_UP] or keys[pygame.K_w]:
            dy -= 1
        if keys[pygame.K_DOWN] or keys[pygame.K_s]:
            dy += 1

        if mouse_pressed[0]:
            mx, my = mouse_pos
            dist_x = mx - self.rect.centerx
            dist_y = my - self.rect.centery
            distance = math.hypot(dist_x, dist_y)
            if distance > 2:
                dx = dist_x / distance
                dy = dist_y / distance
                self.rect.x += int(dx * self.speed)
                self.rect.y += int(dy * self.speed)

        if dx != 0 and dy != 0 and not mouse_pressed[0]:
            dx *= 0.7071
            dy *= 0.7071

        if not mouse_pressed[0]:
            self.rect.x += int(dx * self.speed)
            self.rect.y += int(dy * self.speed)

        self.rect.clamp_ip(pygame.Rect(20, 90, screen_width - 40, screen_height - 110))

    def hit(self):
        """Triggers damage if player is not currently invulnerable."""
        if not self.invulnerable:
            self.lives -= 1
            self.invulnerable = True
            self.invulnerable_timer = self.invulnerability_duration
            self.flash_timer = 0.0
            self.rect.topleft = (100, 160)
            return True
        return False


# =============================================================================
# 4. SHOP MODULE (Star Currency Exchange)
# =============================================================================
class Shop:
    """Manages the in-game shop where players spend star currency."""
    def __init__(self):
        self.message = ""
        self.message_timer = 0

    def handle_input(self, event, player, game_level):
        if event.key == pygame.K_1:
            if player.currency >= 10:
                player.currency -= 10
                player.lives += 1
                self.set_message("Purchased +1 Life!")
            else:
                self.set_message("Not enough stars! Need 10 stars.")
        elif event.key == pygame.K_2:
            if player.currency >= 5:
                player.currency -= 5
                game_level.timer += 10.0
                self.set_message("Purchased +10 Seconds!")
            else:
                self.set_message("Not enough stars! Need 5 stars.")

    def set_message(self, text):
        self.message = text
        self.message_timer = 120

    def update(self):
        if self.message_timer > 0:
            self.message_timer -= 1
            if self.message_timer == 0:
                self.message = ""

    def draw(self, surface, font, player):
        overlay = pygame.Surface((500, 350), pygame.SRCALPHA)
        overlay.fill((30, 20, 50, 230))
        rect = overlay.get_rect(center=(500, 350))
        surface.blit(overlay, rect)

        pygame.draw.rect(surface, (255, 215, 0), rect, 3, border_radius=8)

        title = font.render("✨ COSY VILLAGE SHOP ✨", True, (255, 223, 0))
        surface.blit(title, (rect.centerx - title.get_width() // 2, rect.top + 25))

        item1 = font.render("[1] Extra Life - Cost: 10 Stars", True, (255, 255, 255))
        item2 = font.render("[2] Extra 10s Timer - Cost: 5 Stars", True, (255, 255, 255))
        surface.blit(item1, (rect.left + 40, rect.top + 95))
        surface.blit(item2, (rect.left + 40, rect.top + 145))

        curr_text = font.render(f"Your Star Currency: {player.currency}", True, (100, 255, 150))
        surface.blit(curr_text, (rect.centerx - curr_text.get_width() // 2, rect.top + 205))

        if self.message:
            msg_surf = font.render(self.message, True, (255, 100, 100))
            surface.blit(msg_surf, (rect.centerx - msg_surf.get_width() // 2, rect.top + 250))

        hint = font.render("Press 'E' or 'ESC' to Close Shop", True, (200, 200, 200))
        surface.blit(hint, (rect.centerx - hint.get_width() // 2, rect.bottom - 45))


# =============================================================================
# 5. LEVELS MODULE (Timers Cut by 18s & Path-Aligned Star Placement)
# =============================================================================
class LevelManager:
    """Manages the 3 fantasy levels, countdown timers, and path star generation."""
    def __init__(self):
        self.current_level_num = 1
        self.setup_level(1)

    def setup_level(self, level_num):
        self.current_level_num = level_num
        self.stars = pygame.sprite.Group()
        self.enemies = pygame.sprite.Group()

        # Cut by 18 seconds from previous timers (70 -> 52, 60 -> 42, 50 -> 32)
        if level_num == 1:
            self.name = "Level 1 – Morning Meadow"
            self.timer = 52.0
            self.enemy_count = 2
            self.star_count = 12
        elif level_num == 2:
            self.name = "Level 2 – Twilight Woods"
            self.timer = 42.0
            self.enemy_count = 4
            self.star_count = 15
        elif level_num == 3:
            self.name = "Level 3 – Starfall Village"
            self.timer = 32.0
            self.enemy_count = 6
            self.star_count = 18

        path_anchors = [
            (150, 200), (300, 200), (450, 200), (600, 200), (750, 200), (850, 200),
            (150, 380), (300, 380), (500, 380), (700, 380), (850, 380),
            (150, 550), (350, 550), (500, 550), (650, 550), (850, 550),
            (300, 280), (500, 280), (700, 280), (300, 470), (700, 470)
        ]

        selected_positions = random.sample(path_anchors, min(self.star_count, len(path_anchors)))
        for pos in selected_positions:
            self.stars.add(Star(pos[0] + random.randint(-10, 10), pos[1] + random.randint(-10, 10)))

        for _ in range(self.enemy_count):
            ex = random.randint(200, 800)
            ey = random.randint(150, 550)
            self.enemies.add(Enemy(ex, ey, level_difficulty=level_num))

    def update(self, dt):
        self.timer = max(0.0, self.timer - dt)
        self.stars.update()
        self.enemies.update(1000, 700)


# =============================================================================
# 6. INTERFACE MODULE (Heads-Up Display)
# =============================================================================
class Interface:
    @staticmethod
    def draw_hud(surface, font, player, level_name, timer):
        pygame.draw.rect(surface, (20, 20, 40), (0, 0, 1000, 80))
        pygame.draw.line(surface, (255, 215, 0), (0, 80), (1000, 80), 3)

        lvl_surf = font.render(level_name, True, (255, 223, 0))
        surface.blit(lvl_surf, (500 - lvl_surf.get_width() // 2, 22))

        score_surf = font.render(f"Score: {player.score}", True, (255, 255, 255))
        curr_surf = font.render(f"Stars: {player.currency}", True, (255, 215, 0))
        surface.blit(score_surf, (30, 26))
        surface.blit(curr_surf, (180, 26))

        lives_surf = font.render(f"Lives: {player.lives}", True, (255, 100, 100))
        timer_surf = font.render(f"Time: {int(timer)}s", True, (100, 220, 255))
        surface.blit(lives_surf, (820, 26))
        surface.blit(timer_surf, (700, 26))


# =============================================================================
# 7. MAIN GAME LOOP & STATE CONTROLLER
# =============================================================================
def main():
    pygame.init()
    screen = pygame.display.set_mode((1000, 700))
    pygame.display.set_caption("Little Heaven – Cosy Fantasy Village")
    clock = pygame.time.Clock()

    try:
        font = pygame.font.SysFont("Comic Sans MS", 24)
        title_font = pygame.font.SysFont("Comic Sans MS", 48)
    except Exception:
        font = pygame.font.Font(None, 32)
        title_font = pygame.font.Font(None, 64)

    bg_image = None
    try:
        raw_bg = pygame.image.load(BG_IMAGE_PATH).convert()
        bg_image = pygame.transform.smoothscale(raw_bg, (1000, 700))
    except Exception:
        bg_image = None

    game_state = 'MENU'
    game_completed = False  # Tracks whether all 3 levels have been completed once

    player = Player(100, 160, lives=3, score=0, currency=0)
    level_manager = LevelManager()
    shop = Shop()

    while True:
        dt = clock.tick(60) / 1000.0
        mouse_pos = pygame.mouse.get_pos()
        mouse_pressed = pygame.mouse.get_pressed()
        keys = pygame.key.get_pressed()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()

            if event.type == pygame.KEYDOWN:
                if game_state == 'MENU':
                    if event.key == pygame.K_RETURN:
                        level_manager.setup_level(1)
                        player.rect.topleft = (100, 160)
                        game_state = 'PLAYING'
                    # Allow selecting specific level only after completing the game
                    elif game_completed and event.key in [pygame.K_1, pygame.K_2, pygame.K_3]:
                        selected_lvl = 1 if event.key == pygame.K_1 else (2 if event.key == pygame.K_2 else 3)
                        level_manager.setup_level(selected_lvl)
                        player.rect.topleft = (100, 160)
                        game_state = 'PLAYING'

                elif game_state == 'PLAYING':
                    if event.key == pygame.K_ESCAPE:
                        game_state = 'PAUSED'
                    elif event.key == pygame.K_e:
                        game_state = 'SHOP'

                elif game_state == 'PAUSED':
                    if event.key == pygame.K_ESCAPE:
                        game_state = 'PLAYING'
                    elif event.key == pygame.K_r:
                        # Restart current level without resetting lives
                        level_manager.setup_level(level_manager.current_level_num)
                        player.rect.topleft = (100, 160)
                        game_state = 'PLAYING'
                    elif event.key == pygame.K_m:
                        game_state = 'MENU'

                elif game_state == 'SHOP':
                    if event.key == pygame.K_e or event.key == pygame.K_ESCAPE:
                        game_state = 'PLAYING'
                    else:
                        shop.handle_input(event, player, level_manager)

                elif game_state == 'LEVEL_COMPLETE':
                    if event.key == pygame.K_RETURN:
                        if level_manager.current_level_num < 3:
                            # Lives, score, and currency carry over without resetting lives
                            level_manager.setup_level(level_manager.current_level_num + 1)
                            player.rect.topleft = (100, 160)
                            game_state = 'PLAYING'
                        else:
                            game_completed = True
                            game_state = 'VICTORY'

                elif game_state in ['GAME_OVER', 'VICTORY']:
                    if event.key == pygame.K_r:
                        # Full new run when restarting from Game Over or Victory
                        player = Player(100, 160, lives=3, score=0, currency=0)
                        level_manager.setup_level(1)
                        game_state = 'PLAYING'
                    elif event.key == pygame.K_m:
                        player = Player(100, 160, lives=3, score=0, currency=0)
                        level_manager.setup_level(1)
                        game_state = 'MENU'

        if game_state == 'PLAYING':
            level_manager.update(dt)
            player.update(dt, keys, mouse_pos, mouse_pressed, 1000, 700)

            collected_stars = pygame.sprite.spritecollide(player, level_manager.stars, True)
            for star in collected_stars:
                player.score += 1
                player.currency += 1

            hit_enemies = pygame.sprite.spritecollide(player, level_manager.enemies, False)
            if hit_enemies:
                player.hit()

            if player.lives <= 0:
                game_state = 'GAME_OVER'

            if len(level_manager.stars) == 0:
                game_state = 'LEVEL_COMPLETE'
            elif level_manager.timer <= 0:
                game_state = 'GAME_OVER'

        elif game_state == 'SHOP':
            shop.update()

        # --- RENDERING BACKGROUND & SPRITES ---
        if bg_image:
            screen.blit(bg_image, (0, 0))
        else:
            screen.fill((50, 40, 70))

        if game_state == 'MENU':
            screen.fill((30, 20, 50))
            title = title_font.render("LITTLE HEAVEN: COSY VILLAGE", True, (255, 223, 0))
            sub = font.render("Press [ENTER] to Start Your Journey", True, (200, 200, 255))
            inst1 = font.render("Arrow Keys / WASD to Move | Hold Left-Click for Mouse Mode", True, (180, 220, 180))
            inst2 = font.render("Press 'E' for Shop | Press 'ESC' to Pause", True, (180, 220, 180))

            screen.blit(title, (500 - title.get_width() // 2, 180))
            screen.blit(sub, (500 - sub.get_width() // 2, 290))
            screen.blit(inst1, (500 - inst1.get_width() // 2, 390))
            screen.blit(inst2, (500 - inst2.get_width() // 2, 440))

            if game_completed:
                lvl_select = font.render("Completed! Press [1], [2], or [3] to Select Level", True, (255, 215, 0))
                screen.blit(lvl_select, (500 - lvl_select.get_width() // 2, 520))

        elif game_state in ['PLAYING', 'PAUSED', 'SHOP']:
            level_manager.stars.draw(screen)
            level_manager.enemies.draw(screen)
            screen.blit(player.image, player.rect)

            Interface.draw_hud(screen, font, player, level_manager.name, level_manager.timer)

            if game_state == 'SHOP':
                shop.draw(screen, font, player)
            elif game_state == 'PAUSED':
                overlay = pygame.Surface((1000, 700), pygame.SRCALPHA)
                overlay.fill((0, 0, 0, 160))
                screen.blit(overlay, (0, 0))
                p_text = title_font.render("GAME PAUSED", True, (255, 255, 255))
                r_text = font.render("Press [ESC] to Resume", True, (200, 200, 200))
                restart_text = font.render("Press [R] to Restart Level", True, (200, 200, 200))
                menu_text = font.render("Press [M] to Return to Menu", True, (200, 200, 200))

                screen.blit(p_text, (500 - p_text.get_width() // 2, 220))
                screen.blit(r_text, (500 - r_text.get_width() // 2, 320))
                screen.blit(restart_text, (500 - restart_text.get_width() // 2, 370))
                screen.blit(menu_text, (500 - menu_text.get_width() // 2, 420))

        elif game_state == 'LEVEL_COMPLETE':
            screen.fill((30, 40, 50))
            msg = title_font.render("✨ LEVEL COMPLETED! ✨", True, (255, 215, 0))
            sc = font.render(f"Current Score: {player.score}", True, (255, 255, 255))
            curr = font.render(f"Star Currency: {player.currency}", True, (255, 223, 0))
            lvs = font.render(f"Remaining Lives: {player.lives}", True, (255, 100, 100))
            cont = font.render("Press [ENTER] to Continue to Next Level", True, (100, 255, 150))

            screen.blit(msg, (500 - msg.get_width() // 2, 180))
            screen.blit(sc, (500 - sc.get_width() // 2, 280))
            screen.blit(curr, (500 - curr.get_width() // 2, 325))
            screen.blit(lvs, (500 - lvs.get_width() // 2, 370))
            screen.blit(cont, (500 - cont.get_width() // 2, 460))

        elif game_state == 'GAME_OVER':
            screen.fill((50, 20, 20))
            msg = title_font.render("GAME OVER", True, (255, 80, 80))
            sc = font.render(f"Final Score: {player.score}", True, (255, 255, 255))
            restart = font.render("Press [R] to Restart or [M] for Main Menu", True, (200, 200, 200))

            screen.blit(msg, (500 - msg.get_width() // 2, 220))
            screen.blit(sc, (500 - sc.get_width() // 2, 320))
            screen.blit(restart, (500 - restart.get_width() // 2, 400))

        elif game_state == 'VICTORY':
            screen.fill((30, 60, 40))
            msg = title_font.render("🎉 CONGRATULATIONS! 🎉", True, (255, 223, 0))
            sub = font.render("You successfully saved Starfall Village!", True, (200, 255, 200))
            sc = font.render(f"Total Score: {player.score}", True, (255, 255, 255))
            restart = font.render("Press [R] to Play Again or [M] for Main Menu", True, (200, 200, 200))

            screen.blit(msg, (500 - msg.get_width() // 2, 180))
            screen.blit(sub, (500 - sub.get_width() // 2, 260))
            screen.blit(sc, (500 - sc.get_width() // 2, 340))
            screen.blit(restart, (500 - restart.get_width() // 2, 440))

        pygame.display.flip()


if __name__ == "__main__":
    main()
