Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_BatFormInfo/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_BatFormInfo/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Equipment component2 = .GetComponent<ProjectM.Equipment>()

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    ulong local25 = 0

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'EquipmentType' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		    System.Int32 length = names.Length

		    if (length > 0)

		        System.Boolean isEquipped = .IsEquipped(local4) //(EquipmentType equipmentType)

		        if (isEquipped == False)
		            local4 += 1
		        else
		            System.Int64 local33 = 1
		        endif
                

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 == False)
                    goto INSN_181C0D3FB
                endif

		        T current = .Current

		        if ( <= 0)
                    goto INSN_181C0D3A2
                endif
		        local4 += 1

		        INSN_181C0D3FB:
		        ulong local40 = 0

		        .Dispose()

		        if (local39 != 0)
                    goto INSN_181C0D50B
                endif

		        if (local33 != 0)
                    goto INSN_181C0D453
                endif

		        if (local4 <= 0)
                    goto INSN_181C0D4F2
                endif

		        INSN_181C0D453:

		        Unity.Entities.Entity owner = .GetOwner()

		        Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		          = component3.

		        .CreateScrollingCombatText()

		        ProjectM.Gameplay.Scripting.Script_Buff_BatFormInfo_DataShared component4 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_BatFormInfo_DataShared>()
		        ProjectM.PrefabGUID local46 = component4.DazePrefab

		        System.Boolean boolean3 = .TryInstantiateBuffEntityImmediate(owner, owner, local46, local40) //(Entity creator, Entity target, PrefabGUID prefabGuid, OnSpawnedDelegate callback)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_181C0D50B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_BatFormInfo/Server
	System.Void .ctor()

		base..ctor()
		return


