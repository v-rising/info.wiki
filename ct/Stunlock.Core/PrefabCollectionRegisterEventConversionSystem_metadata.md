Type: ProjectM.PrefabCollectionRegisterEventConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Field: _PrefabEventPool
		Type: System.Collections.Generic.Queue`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _DataEventPool
		Type: System.Collections.Generic.Queue`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ManagedDataPool
		Type: System.Collections.Generic.Queue`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: RegisterPrefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E86060
		Ram Offset 0x185e87260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: assetGuid
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 2:
			Name: prefabEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: isSpawnable
			Type: System.Boolean
			Default Value: False
		Parameter 5:
			Name: memberName
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 7:
			Name: lineNumber
			Type: System.Int32
			Default Value: 0
	Method: RegisterDataEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C4C9A0
		Ram Offset 0x183c4dba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: RegisterManagedPrefabData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C4DAC0
		Ram Offset 0x183c4ecc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: GetNewRegisterPrefabEvent:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x05E85C30
		Ram Offset 0x185e86e30
		Virtual Method Slot: 65535

	Method: GetNewDataEvent:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x05E858B0
		Ram Offset 0x185e86ab0
		Virtual Method Slot: 65535

	Method: GetNewManagedDataEvent:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x05E85A70
		Ram Offset 0x185e86c70
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x05E85E30
		Ram Offset 0x185e87030
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E86550
		Ram Offset 0x185e87750
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
