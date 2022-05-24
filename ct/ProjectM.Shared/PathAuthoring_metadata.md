Type: ProjectM.PathAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Looping
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PathColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: IsVisible
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03871040
		Ram Offset 0x183872240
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
	Method: GetNodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.PathNodeAuthoring>
		File Offset 0x03871700
		Ram Offset 0x183872900
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038719D0
		Ram Offset 0x183872bd0
		Virtual Method Slot: 65535
