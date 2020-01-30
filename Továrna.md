Současně (dočasně) funguje továrna velice jednoduše:

**Každé** zpracování bere **1x uhlí** a **1x pšenici** za **každou zapnutou** továrnu co hráč vlastní.

Z **5x ledku** a **2x síry** vyrobí **4x střelný prach**.

Z **3x střelného prachu**, **1x olova** a **3x železa** vyrobí **3x munici**.

Z **5x bauxitu** vyrobí **3x hliník**.

Z **5x dřeva** vyrobí **4x dřevené uhlí**.

Z **3x ropy** vyrobí **2x naftu**.

Tento proces se opakuje každých 15 vteřin.

```js
if(current.wheat >= 1) {
	newMaterials.wheat = current.wheat - 1;
}else{
	return;
}

if(current.coal >= 1) {
	newMaterials.coal = current.coal - 1;
}else if(cell.type !== 'coal'){
	return;
}

switch(cell.type) {
	case 'coal':
		if(current.wood >= 5 && max.coal > current.coal){
			newMaterials.wood = current.wood - 5;
			newMaterials.coal = current.coal + 4;
		}
		break;
	case 'gunpowder':
		if(current.niter >= 5 && current.sulfur >= 2 && max.gunpowder > current.gunpowder){
			newMaterials.niter = current.niter - 5;
			newMaterials.sulfur = current.sulfur - 2;
			newMaterials.gunpowder = current.gunpowder + 4;
		}
		break;
	case 'ammo':
		if (current.gunpowder >= 3 && current.lead >= 1 && current.iron >= 3 && max.ammo > current.ammo) {
			newMaterials.gunpowder = current.gunpowder - 3;
			newMaterials.lead = current.lead - 1;
			newMaterials.iron = current.iron - 3;
			newMaterials.ammo = current.ammo + 3;
		}
		break;
	case 'fuel':
		if (current.oil >= 3 && max.fuel > current.fuel) {
			newMaterials.oil = current.oil - 3;
			newMaterials.fuel = current.fuel + 2;
		}
		break;
	case 'aluminium':
	default:
		if (current.bauxite >= 5 && max.aluminium > current.aluminium){
			newMaterials.bauxite = current.bauxite - 5;
			newMaterials.aluminium = current.aluminium + 3;
		}
		break;
}
```