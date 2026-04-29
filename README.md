# festival

Descreva aqui as alterações/correções que fez

A linha ordering = ["dia__data", "hora"] serve para ordenar os concertos automaticamente por data e hora, sem ser preciso acrescentar mais código. Sem esta linha os concertos iriam aparecer na ordem em que foram inseridos na base de dados.


1º Alteração - Alterei a linha "dias = Dia.objects.all()" para "dias = Dia.objects.all().order_by('data')", para a aba dias apareça ordenada pelos dias.