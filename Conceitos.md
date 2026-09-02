### 4.1. Orientação a Objetos (POO)
Classes em C# : `PlayerController` (movimentação), `TalismanFragment` (coletável), `TimerManager` (tempo), `GameManager` (estado global do jogo) e `UIManager` (interface).

### 4.2. Interação Teclado e Mouse
* **Teclado:** `WASD` / Setas para movimentação e `Espaço` para pulo.
* **Mouse:** Controle de câmera 3D e navegação pelos menus da UI.

### 4.3. Colisões
* **Triggers:** `SphereCollider` (`IsTrigger`) no fragmento para detectar a coleta via `OnTriggerEnter`.
* **Cenário:** `BoxCollider` e `MeshCollider` em paredes, chão e limites do mapa.

### 4.4. Físicas
Componente `Rigidbody` na Barbie para gravidade e aceleração.


### 4.5. Raycast
* **Ground Check:** `Physics.Raycast` disparado para baixo a partir dos pés da Barbie para autorizar o pulo apenas quando no chão.
* **Câmera:** Raycast para evitar que a câmera atravesse paredes.

### 4.6. Iluminação
`Directional Light` para o sol na floresta, `Spotlights` e `Point Lights` nas tochas do castelo e uma luz pulsante no próprio fragmento para destacar sua posição no mapa.

