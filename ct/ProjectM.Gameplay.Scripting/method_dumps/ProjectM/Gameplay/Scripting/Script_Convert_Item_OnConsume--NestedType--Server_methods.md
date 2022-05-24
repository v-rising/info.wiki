Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		ProjectM.EntityAimData component4 = .GetComponent<ProjectM.EntityAimData>()

		System.Boolean boolean = game.HasFullInventory(owner) //(Entity target)

		if (boolean == False)

		    Unity.Entities.Entity prefabEntity = game.GetPrefabEntity()
		    ulong local12 = 0
		    Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		    [instruction error - managed method being called is null]
		    ulong local14 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()
		    ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate onPlacementResultDelegate = new ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate()
		    ulong local26 = 0

		    onPlacementResultDelegate..ctor(local26, {'OnGetPlacementResult' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.CastleBuilding.Placement.ServerGameManagerGetPlacementResult.GetPlacementResultsAsync()
		else
		    ulong local27 = 0

		    game.PlaySequenceOnPosition()

		    game.CreateScrollingCombatText()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume/Server
	static System.Void OnGetPlacementResult(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.CastleBuilding.Placement.PlacementResult placementResult)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry>()
		  = placementResult.
		Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = placementResult.TileModelsToAttach

		System.Int32 length = .Length

		if (length != 0)

		    Unity.Entities.Entity owner = game.GetOwner()

		    Unity.Transforms.Translation component = .GetComponent<Unity.Transforms.Translation>()
		      = component.

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry> buffer2 = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry> buffer3 = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_Entry>()

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        T item = .Item
		          = .

		        T item2 = .Item
		        ulong local25 = 0
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean = .CheckAnyOrAll()

		        if (boolean != False)

		            System.Boolean boolean2 = game.TryRemoveInventoryItem(owner, local25, 1) //(Entity target, PrefabGUID itemType, Int32 stacks)

		            if (boolean2 != False)
                        goto INSN_18344B4AF
                    endif
		        endif
                
		        local4 += 1

		        System.Int32 length3 = .Length

		        INSN_18344B4AF:

		        System.Boolean boolean3 = game.TryAddInventoryItem(owner, local25, 1, length3) //(Entity target, PrefabGUID itemType, Int32 stacks, Int32& remainingStacks)

		        game.CreateScrollingCombatText()

		        game.PlaySequenceOnPosition()

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume_DataServer>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Convert_Item_OnConsume/Server
	System.Void .ctor()

		base..ctor()
		return


