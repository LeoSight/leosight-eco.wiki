Současně (dočasně) funguje továrna velice jednoduše:

**Každé** zpracování bere **1x uhlí** a **1x pšenici** za **každou** továrnu co hráč vlastní.

Z **5x ledku** a **2x síry** vyrobí **4x střelný prach**.

Z **3x střelného prachu**, **1x olova** a **3x železa** vyrobí **3x munici**.

Z **5x bauxitu** vyrobí **3x hliník**.

Z **5x dřeva** vyrobí **4x dřevené uhlí**.

Tento proces se opakuje každých 15 vteřin.

```js
if(current.wheat >= 1) {
    newMaterials.wheat = current.wheat - 1;
}else{
    return;
}
if(niter >= 5 && sulfur >= 2){
    newMaterials.niter = niter - 5;
    newMaterials.sulfur = sulfur - 2;
    newMaterials.gunpowder = gunpowder + 4;
}
if(gunpowder >= 3 && lead >= 1 && iron >= 3){
    newMaterials.gunpowder = gunpowder - 3;
    newMaterials.lead = lead - 1;
    newMaterials.iron = iron - 3;
    newMaterials.ammo = ammo + 3;
}
if (current.bauxite >= 5 && max.aluminium > current.aluminium){
    newMaterials.bauxite = current.bauxite - 5;
    newMaterials.aluminium = current.aluminium + 3;
}
if(current.wood >= 5 && max.coal > current.coal){
    newMaterials.wood = current.wood - 5;
    newMaterials.coal = current.coal + 4;
}
```