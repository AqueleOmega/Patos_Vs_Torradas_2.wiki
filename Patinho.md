# Patinho
Ele é divido em duas partes: _**Corpo**_ e _**Cabeça**_

## Corpo (Movimentação)
Nós checamos qual tecla (WASD) o player está apertando e damos um valor X(-1(esquerda) a 1(direita) e um valor Y(-1(baixo a 1(cima)) e aplicamos isso no jogador. Quando paramos de apertar uma tecla a fricção desacelera o personagem, fazendo ele desacelerar gradualmente, aproximadamente 50% por 0,5s, ambos eixo X e eixo Y.
```
        if (movendox == true)
        {
            rb.linearVelocity = new Vector2(input.x * velocidade, rb.linearVelocity.y);
        }

        else
        {
            rb.linearVelocity = new Vector2(rb.linearVelocity.x * friction, rb.linearVelocity.y);
        }

        if (movendoy == true)
        {
            rb.linearVelocity = new Vector2(rb.linearVelocity.x, input.y * velocidade);
        }

        else
        {
            rb.linearVelocity = new Vector2(rb.linearVelocity.x, rb.linearVelocity.y * friction);
        }
```
## Cabeça
Checamos qual setinha o jogador está apertando e fazemos a mesma coisa da movimentação, com um valor X e Y, mas invés de ser com movimentação, é com uma bala!, fazendo ela se mexer.
```
    private IEnumerator Andar()
    {
        tiro_ins.linearVelocity = input * velocidade;
        yield return null;
    }
```
# Colisão
Se o jogador infelizmente encostar no [Dummy](https://github.com/AqueleOmega/nomedojogo/wiki/Boss) ele vai levar um (1) de dano no jogador.
```
private void OnTriggerEnter2D(Collider2D collision)
    {
        if (collision.gameObject.CompareTag("Enemy"))
        {
            vida -= 1;
            slidervida.value = vida;
            if (vida <= 0)
            {
                Destroy(gameObject);
            }
        }
     }
```


