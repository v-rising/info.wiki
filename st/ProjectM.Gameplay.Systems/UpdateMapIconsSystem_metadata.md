Type: ProjectM.UpdateMapIconsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateMapIconsSystem/UpdateMapIconsJob

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010C59B0
		Ram Offset 0x1810c65b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010C5D50
		Ram Offset 0x1810c6950
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010C5DB0
		Ram Offset 0x1810c69b0
		Virtual Method Slot: 13

	Method: ResetMapIconUserData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x010C6560
		Ram Offset 0x1810c7160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mapIconData
			Type: ProjectM.MapIconData
			Default Value: 
		Parameter 1:
			Name: getUser
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User>
			Default Value: 
		Parameter 2:
			Name: getAttachMapIconsToEntity
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AttachMapIconsToEntity>
			Default Value: 
		Parameter 3:
			Name: getMapIconPerUserData
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.MapIconPerUserData>
			Default Value: 
		Parameter 4:
			Name: targetEntity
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
