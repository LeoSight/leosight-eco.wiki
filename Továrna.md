Současně (dočasně) funguje továrna velice jednoduše:

Z **5x ledku** a **2x síry** vyrobí **4x střelný prach**.

Z **3x střelného prachu**, **1x olova** a **3x železa** vyrobí **3x munici**.

Tento proces se opakuje každých 15 vteřin.

```js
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
```