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
		File Offset 0x04560C10
		Ram Offset 0x184561810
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
		File Offset 0x01F2A830
		Ram Offset 0x181f2b430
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
		File Offset 0x01F2B950
		Ram Offset 0x181f2c550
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
		File Offset 0x045607E0
		Ram Offset 0x1845613e0
		Virtual Method Slot: 65535

	Method: GetNewDataEvent:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04560460
		Ram Offset 0x184561060
		Virtual Method Slot: 65535

	Method: GetNewManagedDataEvent:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04560620
		Ram Offset 0x184561220
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x045609E0
		Ram Offset 0x1845615e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04561100
		Ram Offset 0x184561d00
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
