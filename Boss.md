# **_Dummy_**
<img width="200" height="200" alt="dummy5" src="https://github.com/user-attachments/assets/20cab1a5-0086-4002-a7c2-0c97617945ca" />

O Dummy é um boss que funciona da seguinte maneira:
### 1. Cada 3 segundos ele escolhe um ataque

Existem 3 ataques:
1.      Dash basico
1.      Pulo
1.      Sequencia de Dash
A maneira que isso é feito é usando o Random.Range, como o seguinte codigo:
```
            int escolha = 0;
            escolha = Random.Range(1,4); //Range(1,4) porque o minimo é 1 e o maximo é 4-1(3)
            if (escolha == 1)
            {
                StartCoroutine(Ataque_base());
            }
            if (escolha == 2)
            {
                StartCoroutine(Pulo());
            }
            if (escolha == 3)
            {
                StartCoroutine(Pursuit());
            }
```
     
### 2. Ele executa esse ataque
Não tem muito oq falar, é isso mesmo. Ela executa um desses 3 ataques
### 3. Repitir
No final de cada ataque tacamos o tempo em 0, para aumentar 3s, como o seguinte codigo fala:
```
    IEnumerator Ataque_base()
    {
        atk = true;
        atk1 = true;
        while (atk1 == true)
        {
            rb.AddForce(transform.right * strengh1);
            yield return new WaitForFixedUpdate();
        }
        tempoAtual = 0f;
        atk = false;
        atk1 = false;
        yield return null;
    }
```
## Parede
Se ele encostar em uma parede, a velocidade dele vira 0 instantaniamente:
```
        if (collision.gameObject.CompareTag("Parede"))
        {
                rb.linearVelocity = Vector2.zero;
        }
```
## Colisão
Se ele tocar em uma bala, ele perde um(1) de vida
```
 if (collision.gameObject.CompareTag("Bala"))
{
vida -= 1;
}
```
Se ele tocar no jogador, o jogador perde um(1) de vida
```
if (collision.gameObject.CompareTag("Enemy"))
        {
            vida -= 1;
            slidervida.value = vida; //mostro a vida na barra de vida
            if (vida <= 0)
            {
                Destroy(gameObject);
            }
        }
```
