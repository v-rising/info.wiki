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
		File Offset 0x02EF0240
		Ram Offset 0x182ef1440
		Virtual Method Slot: 5

	Method: ClearCameraRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024285D0
		Ram Offset 0x1824297d0
		Virtual Method Slot: 65535

	Method: SetOrbitCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF0B10
		Ram Offset 0x182ef1d10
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
		File Offset 0x02EF0960
		Ram Offset 0x182ef1b60
		Virtual Method Slot: 65535

	Method: SetStaticCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF0CB0
		Ram Offset 0x182ef1eb0
		Virtual Method Slot: 65535

	Method: SetTopDownCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF0E60
		Ram Offset 0x182ef2060
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EF0730
		Ram Offset 0x182ef1930
		Virtual Method Slot: 13

	Method: UpdateCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EF1300
		Ram Offset 0x182ef2500
		Virtual Method Slot: 65535

	Method: MakeLocalUserAndAssignCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EEFBE0
		Ram Offset 0x182ef0de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAssignCameraToLocalUser:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EF1010
		Ram Offset 0x182ef2210
		Virtual Method Slot: 65535

	Method: TryUnassignCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EF11E0
		Ram Offset 0x182ef23e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lastCamera
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02EF00B0
		Ram Offset 0x182ef12b0
		Virtual Method Slot: 4
