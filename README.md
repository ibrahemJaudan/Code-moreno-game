import pygame
from sys import exit
import os

pygame.init()

# window 
lebar, tinggi = 1000, 500
window = pygame.display.set_mode((lebar, tinggi))
pygame.display.set_caption("MORENO")
fps = pygame.time.Clock()
font = pygame.font.SysFont(None, 50)

# state
MENU = "menu"
MAIN = "main"
MENANG = "menang"
KALAH = "kalah"
PILIH = "pilih"

state = MENU
karakter = "moreno"

# tombol
btn_main = pygame.Rect(400, 250, 200, 60)
btn_exit = pygame.Rect(400, 330, 200, 60)
btn_moreno = pygame.Rect(100, 200, 150, 150)
btn_super = pygame.Rect(400, 200, 150, 150)
btn_bau = pygame.Rect(700, 200, 150, 150)

# platform
map_width = 3000
platforms = [
    pygame.Rect(0, 450, map_width, 50),
    pygame.Rect(300, 350, 150, 20),
    pygame.Rect(600, 300, 150, 20),
    pygame.Rect(900, 250, 150, 20),
    pygame.Rect(1200, 200, 150, 20),
    pygame.Rect(1500, 350, 200, 20),
    pygame.Rect(2000, 280, 150, 20),
]

# load
def load_gambaran(nama, size=None):
    img = pygame.image.load(os.path.join("gambar", nama))
    if size:
        img = pygame.transform.scale(img, size)
    return img

# asset
moreno = load_gambaran("1meneng.png", (80, 100))
moreno_mlaku = load_gambaran("1 mlaku.png", (100, 100))
moreno_mlaku2 = load_gambaran("1 mlaku kiri.png", (100, 100))
moreno_malku = load_gambaran("1 malku.png", (100, 100))
moreno_malku2 = load_gambaran("1 malku kiri.png", (100, 100))
moreno_lompat = load_gambaran("1 lompat.png", (100, 100))
moreno_lompat2 = load_gambaran("1 lompat kiri.png", (100, 100))

super_idle = load_gambaran("2 meneng.png", (100, 100))
super_mlaku = load_gambaran("2 mlaku.png", (100, 100))
super_mlaku2 = load_gambaran("2 mlaku kiri.png", (100, 100))
super_malku = load_gambaran("2 malku.png", (100, 100))
super_malku2 = load_gambaran("2 malku kiri.png", (100, 100))
super_lompat = load_gambaran("2 lompat.png", (100, 100))
super_lompat2 = load_gambaran("2 lompat kiri.png", (100, 100))

bau_idle = load_gambaran("3.png", (100, 100))

menu_bg = pygame.image.load("gambar/awal.png")
bagron = pygame.image.load("gambar/a.png")
kalah_bg = pygame.image.load("gambar/kalah.png")
pilih_bg = pygame.image.load("gambar/pilih.png")
menang_bg = pygame.image.load("gambar/menang.png")
blok = pygame.transform.scale(pygame.image.load("gambar/suket.png"), (50, 50))

koin_img = load_gambaran("koin.png", (30, 30))
musuh_img = load_gambaran("musuh.png", (50, 50))
musuh_mati_img = load_gambaran("musuh mati.png", (50, 50))

class GameObject:
    def __init__(self, x, y, w, h):
        self.rect = pygame.Rect(x, y, w, h)

    def draw(self, surface, cam_x, img):
        surface.blit(img, (self.rect.x - cam_x, self.rect.y))

class Player(GameObject):
    def __init__(self, x, y):
        super().__init__(x, y, 80, 100)
        self.vel_y = 0
        self.on_ground = False

class Enemy(GameObject):
    def __init__(self, x, y, direction):
        super().__init__(x, y, 60, 60)
        self.dir = direction
        self.alive = True

    def move(self):
        if self.alive:
            self.rect.x += self.dir * 2

        if self.rect.left < 0:
            self.dir = 1
        elif self.rect.right > map_width:
            self.dir = -1

class Coin(GameObject):
    def __init__(self, x, y):
        super().__init__(x, y, 30, 30)

# pilih
def draw_pilih(frame):
    window.blit(pilih_bg, (0, 0))

    if frame < 10:
        window.blit(moreno_mlaku, (btn_moreno.x, btn_moreno.y))
        window.blit(super_mlaku, (btn_super.x, btn_super.y))
    else:
        window.blit(moreno_malku, (btn_moreno.x, btn_moreno.y))
        window.blit(super_malku, (btn_super.x, btn_super.y))

    window.blit(bau_idle, (btn_bau.x, btn_bau.y))

    window.blit(font.render("MORENO", True, (255,255,255)), (btn_moreno.x, btn_moreno.y + 160))
    window.blit(font.render("SUPER", True, (255,255,255)), (btn_super.x, btn_super.y + 160))
    window.blit(font.render("BAU", True, (255,255,255)), (btn_bau.x, btn_bau.y + 160))

# data
coins = []
enemies = []
score = 0
camera_x = 0


def reset_game():
    global player, enemies, coins, score, camera_x

    player = Player(100, 300)
    camera_x = 0

    enemies = [
        Enemy(800, 390, 1),
        Enemy(1600, 390, -1),
        Enemy(2000, 390, 1),
        Enemy(2500, 390, -1),
    ]

    coins = [
        Coin(350, 300),
        Coin(650, 250),
        Coin(950, 200),
        Coin(1200, 150),
        Coin(1800, 220),
        Coin(2300, 180),
    ]

    score = 0

reset_game()

# loop
arah = "diam"
frame = 0
running = True

while running:

    frame = (frame + 1) % 20
    mouse_pos = pygame.mouse.get_pos()

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        if state == MENU:
            if event.type == pygame.MOUSEBUTTONDOWN:
                if btn_main.collidepoint(mouse_pos):
                    state = PILIH
                elif btn_exit.collidepoint(mouse_pos):
                    running = False

        elif state == PILIH:
            if event.type == pygame.MOUSEBUTTONDOWN:
                if btn_moreno.collidepoint(mouse_pos):
                    karakter = "moreno"
                    reset_game()
                    state = MAIN
                elif btn_super.collidepoint(mouse_pos):
                    karakter = "super"
                    reset_game()
                    state = MAIN
                elif btn_bau.collidepoint(mouse_pos):
                    karakter = "bau"
                    reset_game()
                    state = MAIN

        elif state in [MENANG, KALAH]:
            if event.type == pygame.MOUSEBUTTONDOWN:
                if btn_main.collidepoint(mouse_pos):
                    reset_game()
                    state = MAIN
                elif btn_exit.collidepoint(mouse_pos):
                    running = False

    if state == MAIN:
        keys = pygame.key.get_pressed()
        dx = 0

        if keys[pygame.K_a]:
            dx = -5
            arah = "kiri"
        elif keys[pygame.K_d]:
            dx = 5
            arah = "kanan"
        else:
            arah = "diam"

        player.rect.x += dx

        for plat in platforms:
            if player.rect.colliderect(plat):
                if dx > 0:
                    player.rect.right = plat.left
                if dx < 0:
                    player.rect.left = plat.right

        if keys[pygame.K_SPACE] and player.on_ground:
            player.vel_y = -15

        player.vel_y += 0.5
        player.rect.y += player.vel_y
        player.on_ground = False

        for plat in platforms:
            if player.rect.colliderect(plat):
                if player.vel_y > 0:
                    player.rect.bottom = plat.top
                    player.vel_y = 0
                    player.on_ground = True
                elif player.vel_y < 0:
                    player.rect.top = plat.bottom
                    player.vel_y = 0

        camera_x = max(0, min(player.rect.x - lebar//2, map_width - lebar))

        for coin in coins[:]:
            if player.rect.colliderect(coin.rect):
                coins.remove(coin)
                score += 1

        for enemy in enemies:
            enemy.move()

        for enemy in enemies:
            if enemy.alive and player.rect.colliderect(enemy.rect):
                if player.vel_y > 0:
                    enemy.alive = False
                    player.vel_y = -8
                else:
                    state = KALAH

        if player.rect.x > map_width - 200:
            state = MENANG

    window.fill((0,0,0))

    if state == MENU:
        window.blit(menu_bg, (0, 0))
        pygame.draw.rect(window, (0,200,0), btn_main)
        pygame.draw.rect(window, (200,0,0), btn_exit)

        window.blit(font.render("MAIN", True, (255,255,255)), (btn_main.x+50, btn_main.y+10))
        window.blit(font.render("EXIT", True, (255,255,255)), (btn_exit.x+50, btn_exit.y+10))

    elif state == PILIH:
        draw_pilih(frame)

    elif state == MAIN:
        for x in range(0, map_width, bagron.get_width()):
            window.blit(bagron, (x - camera_x, 0))

        for plat in platforms:
            for x in range(plat.x, plat.x+plat.width, 50):
                for y in range(plat.y, plat.y+plat.height, 50):
                    window.blit(blok, (x - camera_x, y))

        for coin in coins:
            coin.draw(window, camera_x, koin_img)

        for enemy in enemies:
            img = musuh_img if enemy.alive else musuh_mati_img
            enemy.draw(window, camera_x, img)

        if karakter == "moreno":
            if not player.on_ground:
                img = moreno_lompat if arah != "kiri" else moreno_lompat2
            elif arah == "kanan":
                img = moreno_mlaku if frame < 10 else moreno_malku
            elif arah == "kiri":
                img = moreno_mlaku2 if frame < 10 else moreno_malku2
            else:
                img = moreno

        elif karakter == "super":
            if not player.on_ground:
                img = super_lompat if arah != "kiri" else super_lompat2
            elif arah == "kanan":
                img = super_mlaku if frame < 10 else super_malku
            elif arah == "kiri":
                img = super_mlaku2 if frame < 10 else super_malku2
            else:
                img = super_idle
        else:
            img = bau_idle

        window.blit(img, (player.rect.x - camera_x, player.rect.y))
        window.blit(font.render(f"Score: {score}", True, (255,255,255)), (20,20))

    elif state == MENANG:
        window.blit(menang_bg, (0, 0))

    elif state == KALAH:
        window.blit(kalah_bg, (0, 0))

    if state in [MENANG, KALAH]:
        pygame.draw.rect(window, (0,200,0), btn_main)
        pygame.draw.rect(window, (200,0,0), btn_exit)
        window.blit(font.render("MAIN LAGI", True, (255,255,255)), (btn_main.x+10, btn_main.y+10))
        window.blit(font.render("EXIT", True, (255,255,255)), (btn_exit.x+50, btn_exit.y+10))

    pygame.display.update()
    fps.tick(60)

pygame.quit()
exit()
