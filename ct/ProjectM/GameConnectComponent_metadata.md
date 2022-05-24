Type: ProjectM.GameConnectComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ConnectString
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ShouldHost
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ServerSaveName
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HostAddress
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HostPort
		Type: System.UInt16
		Offset in Defining Type: 0x38
		Has Default: False

	Field: HostMaxUsers
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: SceneToLoad
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0226CA40
		Ram Offset 0x18226dc40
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
		File Offset 0x0226CCD0
		Ram Offset 0x18226ded0
		Virtual Method Slot: 65535
