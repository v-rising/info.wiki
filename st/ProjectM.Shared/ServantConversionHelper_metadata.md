Type: ProjectM.ServantConversionHelper:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: MAXPOWER
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1000

	Method: GetServantMaxHealth:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01537BD0
		Ram Offset 0x1815387d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: totalPower
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: powerData
			Type: ProjectM.ServantPowerData
			Default Value: 
		Parameter 2:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: GetServantDamage:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01537BD0
		Ram Offset 0x1815387d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: totalPower
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: powerData
			Type: ProjectM.ServantPowerData
			Default Value: 
		Parameter 2:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
	Method: GetPowerFromGear:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01537A70
		Ram Offset 0x181538670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gearLevel
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: proficiency
			Type: System.Single
			Default Value: 
	Method: GetRandomizedConvertedStats:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01537A90
		Ram Offset 0x181538690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bloodQuality
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: randomHelper
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 2:
			Name: lowPower
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: highPower
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: lowProficiency
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: highProficeny
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: randomizePower
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: randomizeProficiency
			Type: System.Int32
			Default Value: 