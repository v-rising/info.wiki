Type: ProjectM.CastleBuffsHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: ApplyBuff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C97790
		Ram Offset 0x182c98990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffPrefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: collectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 4:
			Name: getBuffComponentFuncs
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 5:
			Name: spawnBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 6:
			Name: destroyBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: RemoveBuff:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C97950
		Ram Offset 0x182c98b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffPrefabGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: collectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: getBuffComponentFuncs
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 4:
			Name: destroyBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
