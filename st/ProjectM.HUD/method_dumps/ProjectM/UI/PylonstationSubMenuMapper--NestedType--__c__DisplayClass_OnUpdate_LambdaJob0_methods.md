Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity menuEntity, ProjectM.UI.PylonstationSubMenu menu)
		ulong local5 = 0
		System.Int32 96 = 96
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget componentData = .GetComponentData<ProjectM.UI.PylonstationSubMenuMapper/PylonstationTarget>(menuEntity) //(Entity entity)
		endif
        
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> recipesDatas = this.recipesDatas

		recipesDatas.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		ProjectM.UI.StunHovereableButton upgradeButton = menu.UpgradeButton
		ulong local18 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(upgradeButton, local18) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18102C8DD
        endif
		ProjectM.UI.StunHovereableButton upgradeButton2 = menu.UpgradeButton

		if (upgradeButton2.Hovered == local5)
            goto INSN_18102C8DD
        endif
		UnityEngine.RectTransform tooltipAnchor_Upgrade = menu.TooltipAnchor_Upgrade
		ProjectM.UI.FakeTooltip fakeTooltip = menu.FakeTooltip

		UnityEngine.Transform transform = tooltipAnchor_Upgrade.transform

		UnityEngine.Vector3 position = tooltipAnchor_Upgrade.position

		System.String string = .ToString()

		System.Boolean boolean3 = fakeTooltip.SetTooltip()

		INSN_18102C8DD:
		ProjectM.UI.FakeTooltip fakeTooltip2 = menu.FakeTooltip

		fakeTooltip2.DisableTooltip()
		ProjectM.UI.StunHovereableButton penaltyInfo = menu.PenaltyInfo
		ProjectM.UI.BloodFountainPenaltiesTooltip penaltiesTooltip = menu.PenaltiesTooltip

		if (penaltyInfo.Hovered != local5)
            goto INSN_18102C919
        endif

		INSN_18102C919:

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.BloodFountainPenaltiesTooltip>(penaltiesTooltip, True) //(T behaviour, Boolean isActive)

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.Pylonstation>(local7) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181030218
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.CastleWorkstation>(local7) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181030218
        endif
		ulong local51 = 0

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.Pylonstation componentData2 = .GetComponentData<ProjectM.Pylonstation>(local51) //(Entity entity)
		  = componentData2.
		ulong local58 = 0

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		ProjectM.CastleWorkstation componentData3 = .GetComponentData<ProjectM.CastleWorkstation>(local58) //(Entity entity)
		ulong local61 = 0

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		ProjectM.CastleBuilding.CastleHeart componentData4 = .GetComponentData<ProjectM.CastleBuilding.CastleHeart>(local61) //(Entity entity)
		ulong local64 = 0

		[instruction error - managed method being called is null]
		ulong local65 = 0
		System.Double local66 = componentData4.CastleSiegeEndTime

		[instruction error - managed method being called is null]

		System.DateTime dateTime = .GetDateTime()
		ProjectM.CastleDamageMode castleDamageMode = this.balanceSettings.CastleDamageMode
		System.Boolean local71 = castleDamageMode != constant141

		if (castleDamageMode != constant142)
            goto INSN_18102CAB8
        endif

		System.Boolean isVSCastleActive = .IsVSCastleActive()

		INSN_18102CAB8:

		..ctor(4, local65) //(Int32 initialCapacity, Allocator allocator)

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Entities.Entity localPlayer = this.localPlayer

		System.Boolean isAllies = .IsAllies(localPlayer, local7) //(Entity selfEntity, Entity targetEntity)
		menu.isAllied = isAllies

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.InventoryOwner>(local7) //(Entity entity)

		if (boolean6 == False)
            goto INSN_18102CB9C
        endif

		Unity.Entities.EntityManager entityManager9 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local85 = 0

		ItemGridSelectionEntry.CreateInventorySlotDatas()

		INSN_18102CB9C:
		ulong local87 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		ProjectM.StationServants componentData5 = .GetComponentData<ProjectM.StationServants>(local7) //(Entity entity)
		ulong local93 = 0

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>(local93) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18102CE75
        endif

		ProjectM.RefinementstationRecipesBuffer item = .Item
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		ProjectM.PrefabGUID local100 = item.RecipeGuid

		System.Boolean boolean7 = gameDataSystem.TryGetValue()

		if (boolean7 == False)
            goto INSN_18102CE56
        endif

		Unity.Entities.DynamicBuffer`1<T> item2 = gameDataSystem.Item

		System.Int32 length2 = gameDataSystem.Length

		if (length2 <= 0)
            goto INSN_18102CD38
        endif

		ProjectM.RecipeOutputBuffer item3 = gameDataSystem.Item
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry
		ProjectM.PrefabGUID local108 = item3.Guid

		System.Boolean boolean8 = gameDataSystem2.TryGet<ProjectM.ManagedItemData>()
		local87 += 1

		System.Int32 length3 = gameDataSystem2.Length

		INSN_18102CD38:

		Unity.Entities.DynamicBuffer`1<T> item4 = gameDataSystem2.Item
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> recipesDatas2 = this.recipesDatas

		[instruction error - managed method being called is null]

		recipesDatas2.Add()
		ulong local116 = 0

		INSN_18102CE56:
		local87 += 1

		System.Int32 length4 = recipesDatas2.Length

		INSN_18102CE75:
		ulong local118 = 0

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.PylonstationUpgradesBuffer> buffer2 = .GetBuffer<ProjectM.PylonstationUpgradesBuffer>(local118) //(Entity entity)

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_18102D777
        endif

		ProjectM.PylonstationUpgradesBuffer item5 = .Item
		ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem
		ProjectM.PrefabGUID local125 = item5.UpgradeGuid

		System.Boolean boolean9 = gameDataSystem3.TryGetValue()

		if (boolean9 == False)
            goto INSN_18102D56B
        endif
		boolean9 += 1

		if (gameDataSystem3 != boolean9)
            goto INSN_18102D56B
        endif
		UnityEngine.RectTransform upgradeCastleWindow = menu.UpgradeCastleWindow

		[instruction error - managed method being called is null]
		ProjectM.UI.StunHovereableButton upgradeButton3 = menu.UpgradeButton

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> item6 = upgradeButton3.Item

		System.Int32 length6 = upgradeButton3.Length

		if (length6 <= 0)
            goto INSN_18102D509
        endif
		ProjectM.UI.PylonstationShortMenuEntry[] upgradesEntries = menu.UpgradesEntries

		if (local116 >= upgradesEntries.Length)
            goto INSN_18102D505
        endif

		ProjectM.UpgradeRequirementBuffer item7 = upgradeButton3.Item
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.ManagedDataRegistry managedDataRegistry2 = upgradeButton3.ManagedDataRegistry

		System.Boolean boolean10 = upgradeButton3.TryGet<ProjectM.ManagedItemData>()

		if (boolean10 == False)
            goto INSN_18102D484
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean11 = upgradeButton3.TryGetValue()

		if (boolean11 == False)
            goto INSN_18102D484
        endif
		ProjectM.UI.PylonstationShortMenuEntry[] upgradesEntries2 = menu.UpgradesEntries
		ProjectM.UI.PylonstationShortMenuEntry pylonstationShortMenuEntry = upgradesEntries2[local116]

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.PylonstationShortMenuEntry>(pylonstationShortMenuEntry, True) //(T behaviour, Boolean isActive)
		ProjectM.UI.PylonstationShortMenuEntry[] upgradesEntries3 = menu.UpgradesEntries
		ProjectM.UI.PylonstationShortMenuEntry pylonstationShortMenuEntry2 = upgradesEntries3[local116]
		UnityEngine.UI.Image icon = pylonstationShortMenuEntry2.Icon
		ulong local145 = 0

		icon.set_sprite()

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		System.Boolean boolean12 = ProjectM.InventoryUtilities.HasItemInInventory2()

		if (boolean12 == False)
            goto INSN_18102D14C
        endif

		INSN_18102D14C:
		ProjectM.UI.PylonstationShortMenuEntry[] upgradesEntries4 = menu.UpgradesEntries
		ProjectM.UI.PylonstationShortMenuEntry pylonstationShortMenuEntry3 = upgradesEntries4[local116]
		LocalizedText amount = pylonstationShortMenuEntry3.Amount

		amount.SetColor(local7) //(Color color)
		ProjectM.UI.PylonstationShortMenuEntry[] upgradesEntries5 = menu.UpgradesEntries
		ProjectM.UI.PylonstationShortMenuEntry pylonstationShortMenuEntry4 = upgradesEntries5[local116]
		LocalizedText amount2 = pylonstationShortMenuEntry4.Amount

		System.String string2 = pylonstationShortMenuEntry4.ToString()

		System.String string3 = pylonstationShortMenuEntry4.ToString()

		System.String string4 = System.String.Concat(string2, " / ", string3) //(String str0, String str1, String str2)

		amount2.ForceSet(string4) //(String text)
		ProjectM.UI.PylonstationShortMenuEntry[] upgradesEntries6 = menu.UpgradesEntries
		ProjectM.UI.PylonstationShortMenuEntry pylonstationShortMenuEntry5 = upgradesEntries6[local116]

		if (pylonstationShortMenuEntry5._Hover == False)
            goto INSN_18102D4E4
        endif
		UnityEngine.RectTransform tooltipAnchor_Upgrade2 = menu.TooltipAnchor_Upgrade

		UnityEngine.Transform transform2 = tooltipAnchor_Upgrade2.transform



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.PylonstationSubMenuMapper/<>c__DisplayClass23_0& displayClass)
		this.<>4__this = constant1
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> recipesDatas = displayClass.recipesDatas
		this.recipesDatas = recipesDatas
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.localPlayer = localPlayer
		this.gameDataSystem = gameDataSystem
		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> getOutputItems = displayClass.getOutputItems
		ProjectM.Network.UserHeartCount heartCount = displayClass.heartCount
		  = displayClass.
		this.heartCount = heartCount
		this.getOutputItems = getOutputItems
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeRequirementBuffer> getRequirements = displayClass.getRequirements
		this.getRequirements = getRequirements
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.UpgradeRequirementBuffer> getUpgradeReq = displayClass.getUpgradeReq
		this.getUpgradeReq = getUpgradeReq
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.CastleClaimRequirementBuffer> getCastleClaimReq = displayClass.getCastleClaimReq
		this.getCastleClaimReq = getCastleClaimReq
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.CastleDestroyRequirementBuffer> getCastleDestroyReq = displayClass.getCastleDestroyReq
		this.getCastleDestroyReq = getCastleDestroyReq
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.PylonstationSubMenuMapper/<>c__DisplayClass23_0& displayClass)
		displayClass.<>4__this = constant1
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> recipesDatas = this.recipesDatas
		displayClass.recipesDatas = recipesDatas
		Unity.Entities.Entity localPlayer = this.localPlayer
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.localPlayer = localPlayer
		displayClass.gameDataSystem = gameDataSystem
		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> getOutputItems = this.getOutputItems
		ProjectM.Network.UserHeartCount heartCount = this.heartCount
		  = this.
		displayClass.heartCount = heartCount
		displayClass.getOutputItems = getOutputItems
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeRequirementBuffer> getRequirements = this.getRequirements
		displayClass.getRequirements = getRequirements
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.UpgradeRequirementBuffer> getUpgradeReq = this.getUpgradeReq
		displayClass.getUpgradeReq = getUpgradeReq
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.CastleClaimRequirementBuffer> getCastleClaimReq = this.getCastleClaimReq
		displayClass.getCastleClaimReq = getCastleClaimReq
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.CastleDestroyRequirementBuffer> getCastleDestroyReq = this.getCastleDestroyReq
		displayClass.getCastleDestroyReq = getCastleDestroyReq
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.PylonstationSubMenu pylonstationSubMenu = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.PylonstationSubMenuMapper componentSystem, ProjectM.UI.PylonstationSubMenuMapper/<>c__DisplayClass23_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PylonstationSubMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass23_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.PylonstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


