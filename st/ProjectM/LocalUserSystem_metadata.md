Type: ProjectM.LocalUserSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _CameraRequest
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SetLocalUserEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _RunSystemQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CameraEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _CameraType
		Type: ProjectM.CameraType
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SingletonEntityQuery_ClientNetworkState_17
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SingletonEntityQuery_CameraRequest_18
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_19
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C1B5F0
		Ram Offset 0x184c1c1f0
		Virtual Method Slot: 5

	Method: ClearCameraRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D07E10
		Ram Offset 0x180d08a10
		Virtual Method Slot: 65535

	Method: SetOrbitCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1BEC0
		Ram Offset 0x184c1cac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: targetPosition
			Type: System.Nullable`1<Unity.Transforms.Translation>
			Default Value: 
	Method: SetFreeCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1BD10
		Ram Offset 0x184c1c910
		Virtual Method Slot: 65535

	Method: SetStaticCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1C060
		Ram Offset 0x184c1cc60
		Virtual Method Slot: 65535

	Method: SetTopDownCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1C210
		Ram Offset 0x184c1ce10
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C1BAE0
		Ram Offset 0x184c1c6e0
		Virtual Method Slot: 13

	Method: UpdateCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C1C6B0
		Ram Offset 0x184c1d2b0
		Virtual Method Slot: 65535

	Method: MakeLocalUserAndAssignCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C1AF90
		Ram Offset 0x184c1bb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAssignCameraToLocalUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C1C3C0
		Ram Offset 0x184c1cfc0
		Virtual Method Slot: 65535

	Method: TryUnassignCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C1C590
		Ram Offset 0x184c1d190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lastCamera
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04C1B460
		Ram Offset 0x184c1c060
		Virtual Method Slot: 4
