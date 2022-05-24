Type: WorkstationUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUtils
	static System.Boolean TryFindQueuedCraftAction(Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> actions, ProjectM.PrefabGUID recipeGuid, ProjectM.QueuedWorkstationCraftAction& craftAction, System.Int32& craftIndex)
		System.Int32 local4 = recipeGuid.GuidHash
		ulong local5 = 0

		System.Int32 length = actions.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_182729E29
            endif
		    local5 += 1

		    System.Int32 length2 = actions.Length
		endif
        
		ulong local11 = 0
		craftAction.InitiateUser = local11
		craftAction.RecipeGuid = local11
		craftAction.Status = local11
		craftAction.ItemRequirementsCount = local11
		return local11

		INSN_182729E29:

		T item2 = .Item
		  = .
		craftAction.InitiateUser = constant16
		craftAction.ItemRequirementsCount = 0
		craftIndex.m_value = local5



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUtils
	static System.Int32 GetTypeAmount(Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> actions, ProjectM.PrefabGUID recipeGuid)
		System.Int32 local2 = recipeGuid.GuidHash
		ulong local3 = 0

		System.Int32 length = actions.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
		        local3 += 1
		    endif
            
		    local3 += 1

		    System.Int32 length2 = actions.Length
		endif
        
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUtils
	static System.Boolean TryFindLastIndex(Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> actions, ProjectM.PrefabGUID recipeGuid, System.Int32& lastIndex)
		System.Int32 local3 = recipeGuid.GuidHash

		System.Int32 length = actions.Length

		T item = .Item

		[instruction error - managed method being called is null]

		if (item == 0)
		    ulong local8 = 0
		    return local8
		endif
        
		lastIndex.m_value = length



	Generated Pseudocode:

	Declaring Type: ProjectM.WorkstationUtils
	static System.Int32 GetQueueSpot(Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> actions, System.Int32 index)
		ulong local2 = 0

		System.Int32 length = actions.Length

		if (local2 < length)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
		         += 1
		    endif
            

		    T item2 = .Item
		    local2 += 1

		    if (local2 > index)
		    endif
            
		    return -1


