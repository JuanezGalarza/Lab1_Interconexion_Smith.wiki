<img width="671" height="367" alt="image" src="https://github.com/user-attachments/assets/12fbfd47-5f6c-4e14-a8fd-4bb11646080c" />

<html>
<body>
<!--StartFragment--><p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="12:1-12:252;218-469">Escogimos una topología en <strong>estrella extendida</strong> con estructura jerárquica. Cada dispositivo final tiene su propio enlace hacia un concentrador (el switch o el punto de acceso), y esos concentradores se conectan a un router que da salida al exterior.</p>

<p class="font-claude-response-body break-words whitespace-normal" dir="ltr" data-sourcepos="14:1-14:40;471-510">Por qué descartamos las otras opciones:</p>

<div dir="ltr" class="overflow-x-auto w-full pl-[var(--msg-block-inset,0.5rem)] pr-2 mb-6 print:overflow-x-visible" data-sourcepos="16:1-21:195;512-1259">
Topología | Por qué no
-- | --
Bus | Todos comparten un solo medio. Una falla en el troncal deja sin servicio a toda la casa y las colisiones aumentan con cada equipo que se conecta. Está en desuso [1].
Anillo | Cada nodo tiene que retransmitir al siguiente, así que una desconexión rompe el anillo. No sirve con equipos que se apagan o se llevan, como el portátil y el celular.
Malla | Muy buena redundancia, pero la cantidad de enlaces crece de forma cuadrática con los nodos. No se justifica el costo para cinco equipos domésticos.
Estrella extendida | La que usamos. Una falla en un enlace solo afecta a ese equipo, la administración queda centralizada y agregar un dispositivo es conectar un puerto más [1], [2].

</div><!--EndFragment-->
</body>
</html>