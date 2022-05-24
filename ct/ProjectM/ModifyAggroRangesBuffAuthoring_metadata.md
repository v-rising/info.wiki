Type: ProjectM.ModifyAggroRangesBuffAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ModifyAggroCircleRadius
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AggroCircleRadiusFactor
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ModifyAggroConeRadius
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AggroConeRadiusFactor
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ModifyAlertCircleRadius
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AlertCircleRadiusFactor
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ModifyAlertConeRadius
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AlertConeRadiusFactor
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C6C00
		Ram Offset 0x1835c7e00
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
