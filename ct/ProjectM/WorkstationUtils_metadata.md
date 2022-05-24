Type: ProjectM.WorkstationUtils:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: MAX_CRAFT_QUEUE_SIZE
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Method: TryFindQueuedCraftAction:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02728B40
		Ram Offset 0x182729d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: actions
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction>
			Default Value: 
		Parameter 1:
			Name: recipeGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: craftAction
			Type: ProjectM.QueuedWorkstationCraftAction
			Default Value: 
		Parameter 3:
			Name: craftIndex
			Type: System.Int32
			Default Value: 
	Method: GetTypeAmount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027289B0
		Ram Offset 0x182729bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: actions
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction>
			Default Value: 
		Parameter 1:
			Name: recipeGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryFindLastIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02728A80
		Ram Offset 0x182729c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: actions
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction>
			Default Value: 
		Parameter 1:
			Name: recipeGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: lastIndex
			Type: System.Int32
			Default Value: 
	Method: GetQueueSpot:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027288C0
		Ram Offset 0x182729ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: actions
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction>
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 