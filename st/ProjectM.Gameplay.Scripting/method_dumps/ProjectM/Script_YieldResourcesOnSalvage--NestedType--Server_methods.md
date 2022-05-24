Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Script_YieldResourcesOnSalvageElement> buffer = .GetBuffer<ProjectM.Script_YieldResourcesOnSalvageElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer2 = .GetBuffer<ProjectM.DropTableBuffer>()
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)
		    System.Int64 local9 = 0x38000000

		    T item = .Item

		    if (constant31 == 4)

		        System.Boolean boolean = .TryGetValue()

		        if (boolean != False)

		            System.Boolean boolean2 = game.TryGetBuffer<ProjectM.DropTableDataBuffer>()

		            if (boolean2 != False)

		                System.Boolean boolean3 = game.TryGetBuffer<ProjectM.DropTableDataBuffer>()

		                if (boolean3 != False)

		                    ..ctor()

		                    ProjectM.DropUtils.GetItemsFromDropTable()

		                    ProjectM.ServerGameBalanceSettings singleton = .GetSingleton<ProjectM.ServerGameBalanceSettings>()
		                    ulong local20 = 0

		                    System.Int32 length2 = .Length

		                    if (length2 > 0)
		                        local9 += length2

		                        T item2 = .Item
		                          = .

		                        T item3 = .Item
		                          =  * .

		                        System.Int32 int32 = local9.Add(item3) //(T elem)
		                        local20 += 1

		                        System.Int32 length3 = .Length
		                    endif
                            
		                    local6 += 1

		                    System.Int32 length4 = .Length
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage/Server
	static System.Void YieldResourceOnGameplayEvent(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0

		ProjectM.YieldResourcesOnSalvage component = .GetComponent<ProjectM.YieldResourcesOnSalvage>()
		Unity.Entities.Entity target = gameplayEvent.Target
		ProjectM.PrefabGUID impactMapping = component.ImpactMapping

		ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.YieldResourcesOnSalvage>(target) //(Entity entity)

		if (component2 != 0)
		    Unity.Entities.Entity target2 = gameplayEvent.Target

		    ProjectM.EntityOwner component3 = game.GetComponent<ProjectM.EntityOwner>(target2) //(Entity entity)
		endif
        

		ProjectM.UnitStats unitStats = ProjectM.UnitStats.Default()

		ProjectM.UnitStats component4 = game.GetComponent<ProjectM.EntityOwner>(target) //(Entity entity)

		if (component4 == 0)
            goto INSN_181CEF00A
        endif

		INSN_181CEF00A:

		Unity.Entities.DynamicBuffer`1<ProjectM.Script_YieldResourcesOnSalvageElement> buffer = game.GetBuffer<ProjectM.Script_YieldResourcesOnSalvageElement>()
		 -= constant30

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181CEF347
        endif

		T item = .Item

		if (Math == 0)
            goto INSN_181CEF1E7
        endif

		if (Math != 2)
            goto INSN_181CEF2C9
        endif

		if ( <= 0)
            goto INSN_181CEF2C9
        endif
		ulong local19 = 0

		[instruction error - managed method being called is null]
		System.Int32 local21 = impactMapping.GuidHash

		Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		Unity.Transforms.Translation component5 = game.GetComponent<Unity.Transforms.Translation>()
		  = component5.

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		ProjectM.LastTranslation component6 = game.GetComponent<ProjectM.LastTranslation>()
		  = component6.

		game.SetComponentImmediate<ProjectM.LastTranslation>()
		ulong local25 = 0

		game.AddComponentData<ProjectM.DestroyWhenDisabled>(entity, local25) //(Entity entity, T componentData)

		if ( != 0)
            goto INSN_181CEF130
        endif

		INSN_181CEF1E7:

		if ( <= 0)
            goto INSN_181CEF2C9
        endif
		ulong local26 = 0
		System.Int32 local27 = impactMapping.GuidHash

		System.Boolean boolean = game.TryAddInventoryItem()

		if (boolean != False)
            goto INSN_181CEF253
        endif

		if (AddComponentData <= 0)
            goto INSN_181CEF2C9
        endif
		System.Int32 local30 = impactMapping.GuidHash

		game.CreateDroppedItemEntity()

		INSN_181CEF253:
		ProjectM.PrefabGUID resourceGain_Type = game.SCTTypes.ResourceGain_Type

		Unity.Transforms.Translation component7 = game.GetComponent<Unity.Transforms.Translation>()
		System.Int32 local34 = resourceGain_Type.GuidHash
		  = component7.

		game.CreateScrollingCombatText()

		INSN_181CEF2C9:

		Unity.Entities.DynamicBuffer`1<ProjectM.Script_YieldResourcesOnSalvageElement> buffer2 = game.GetBuffer<ProjectM.Script_YieldResourcesOnSalvageElement>()
		System.Int32 local37 = resourceGain_Type.GuidHash

		.set_Item()
		resourceGain_Type += 1

		System.Int32 length2 = .Length

		INSN_181CEF347:

		game.AddComponentData<ProjectM.WasSalvaged>()

		game.Destroy()

		game.SetComponentImmediate<ProjectM.YieldResourcesOnSalvage>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_YieldResourcesOnSalvage/Server
	System.Void .ctor()

		base..ctor()
		return


