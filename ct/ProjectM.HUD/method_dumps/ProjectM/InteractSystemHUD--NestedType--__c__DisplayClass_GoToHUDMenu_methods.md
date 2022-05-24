Type: <>c__DisplayClass_GoToHUDMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.GoToHUDMenu& goToHUDMenu, ProjectM.EntityOwner& owner, ProjectM.SpellTarget& interactTarget, ProjectM.Network.NetworkId& networkId)
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		[instruction error - managed method being called is null]

		if (local6 == 0)
		    ulong local10 = 0

		    if (constant52 > local10)
		        ProjectM.InteractSystemHUD <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Age>(entityManager, entity, local9) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean != False)
		        endif
                
		        ProjectM.UI.HUDMenuType menuType = goToHUDMenu.MenuType
		        this.expectedMenuType = menuType

		        if (goToHUDMenu.IsHandled != local8)
                    goto INSN_181D6A632
                endif
		        goToHUDMenu.IsHandled = True

		        if (this.currentHUDMenu == menuType)
                    goto INSN_181D6A632
                endif
		        this.currentHUDMenu = menuType

		        if (local6 > 22)
                    goto INSN_181D6A5D8
                endif
		         += constant59
		        ulong local16 = 0

		        ..ctor()
		        System.Int32 local17 = menuType.value__

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.ContainerMenu/InitData>()
		        ulong local18 = 0

		        ..ctor(local17) //(T value)
		        System.Int32 local19 = menuType.value__

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.WorkstationMenu/InitData>()
		        ProjectM.InteractSystemHUD <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean2 = <>4__this2.HasComponent<ProjectM.UseThrone>(entity) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_181D69F87
                endif
		        ProjectM.InteractSystemHUD <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        System.Boolean boolean3 = <>4__this3.HasComponent<ProjectM.UseRelicRadar>(entity) //(Entity entity)

		        if (boolean3 != False)
                    goto INSN_181D69F7A
                endif
		        ProjectM.InteractSystemHUD <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        System.Boolean boolean4 = <>4__this4.HasComponent<ProjectM.SelectStartGraveyard>(entity) //(Entity entity)

		        if (boolean4 != False)
                    goto INSN_181D69F70
                endif
		        ProjectM.InteractSystemHUD <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.UseWaypoint>()

		        if (boolean5 != False)
                    goto INSN_181D69BB2
                endif

		        INSN_181D69BB2:

		        System.Int32 length = .Length

		        if (length <= 1)
                    goto INSN_181D69E38
                endif
		        ProjectM.InteractSystemHUD <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemOfCategory()

		        if (boolean6 != False)
                    goto INSN_181D69D5E
                endif
		        ProjectM.InteractSystemHUD <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        System.Boolean boolean7 = EntityManagerExtensions.TryGetBuffer<ProjectM.FollowerBuffer>()

		        if (boolean7 == False)
                    goto INSN_181D69FA3
                endif

		        System.Int32 length2 = entityManager7.Length

		        if (length2 <= 0)
                    goto INSN_181D69FA3
                endif

		        System.String string = StunLocalization.Localization.Get()
		        ProjectM.InteractSystemHUD <>4__this8 = this.<>4__this
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this8._PrefabCollectionSystem

		        Unity.Entities.Entity scrollingCombatTextEventPrefab = _PrefabCollectionSystem.ScrollingCombatTextEventPrefab

		        Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		        ulong local60 = 0
		        System.Int32 128 = 128
		          = fixedString512.

		        if (_PrefabCollectionSystem != 0)
                    goto INSN_181D69CF1
                endif

		        INSN_181D69D5E:

		        System.String string2 = StunLocalization.Localization.Get()
		        ProjectM.InteractSystemHUD <>4__this9 = this.<>4__this
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = <>4__this9._PrefabCollectionSystem

		        Unity.Entities.Entity scrollingCombatTextEventPrefab2 = _PrefabCollectionSystem2.ScrollingCombatTextEventPrefab

		        Unity.Collections.FixedString512 fixedString5122 = Unity.Collections.FixedString512.op_Implicit()
		        ulong local74 = 0
		        System.Int32 128 = 128
		          = fixedString5122.

		        if (_PrefabCollectionSystem2 != 0)
                    goto INSN_181D69DE0
                endif

		        INSN_181D69E38:

		        System.String string3 = StunLocalization.Localization.Get()
		        ProjectM.InteractSystemHUD <>4__this10 = this.<>4__this
		        EntityCommandBufferSafe entityCommandBuffer = this.entityCommandBuffer
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = <>4__this10._PrefabCollectionSystem

		        Unity.Entities.Entity scrollingCombatTextEventPrefab3 = _PrefabCollectionSystem3.ScrollingCombatTextEventPrefab

		        Unity.Collections.FixedString512 fixedString5123 = Unity.Collections.FixedString512.op_Implicit()
		        ulong local87 = 0
		        System.Int32 128 = 128
		          = fixedString5123.

		        if (_PrefabCollectionSystem3 != 0)
                    goto INSN_181D69EC0
                endif

		        Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.CreateLocal()
		        EntityCommandBufferSafe entityCommandBuffer2 = this.entityCommandBuffer
		        ulong local95 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityCommandBuffer2, entity, local95) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)

		        INSN_181D69F70:

		        INSN_181D69F7A:
		        System.Int64 local97 = 4

		        INSN_181D69F87:

		        INSN_181D69FA3:
		        ProjectM.UI.HUDMenuType expectedMenuType = this.expectedMenuType
		        ulong local101 = 0

		        ..ctor(entity) //(T value)
		        System.Int32 local102 = expectedMenuType.value__

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.MapMenu/InitData>()
		        ulong local103 = 0

		        ..ctor(local101) //(T value)
		        System.Int32 local104 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.RefinementstationMenu/InitData>()
		        ulong local105 = 0

		        ..ctor(local103) //(T value)
		        System.Int32 local106 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.RepairstationMenu/InitData>()
		        ulong local107 = 0

		        ..ctor(local105) //(T value)
		        System.Int32 local108 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.AltarstationMenu/InitData>()
		        ulong local109 = 0

		        ..ctor(local107) //(T value)
		        System.Int32 local110 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.UnitSpawnerstationMenu/InitData>()
		        ulong local111 = 0

		        ..ctor(local109) //(T value)
		        System.Int32 local112 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.ServantCoffinstationMenu/InitData>()
		        ProjectM.InteractSystemHUD <>4__this11 = this.<>4__this

		        Unity.Entities.EntityManager entityManager8 = <>4__this11.EntityManager

		        System.Boolean boolean8 = <>4__this11.HasComponent<ProjectM.UseMirror>()

		        if (boolean8 == False)
                    goto INSN_181D6A27D
                endif
		        System.Int64 local117 = 1

		        INSN_181D6A27D:

		        System.String string4 = System.String.Format("Opening {0} in Mode: {1}", "CharacterCreationMenu", boolean8) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string4) //(Object message)
		        ProjectM.UI.HUDMenuType expectedMenuType2 = this.expectedMenuType
		        ulong local122 = 0

		        ..ctor(local111) //(T value)
		        System.Int32 local123 = expectedMenuType2.value__

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.CharacterCreationMenu/InitData>()
		        ulong local124 = 0

		        ..ctor(local122) //(T value)
		        System.Int32 local125 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.ResearchstationMenu/InitData>()
		        ulong local126 = 0

		        ..ctor(local124) //(T value)
		        System.Int32 local127 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.PylonstationMenu/InitData>()
		        ulong local128 = 0

		        ..ctor(local126) //(T value)
		        System.Int32 local129 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.BloodAltarMenu/InitData>()
		        ulong local130 = 0

		        ..ctor(local128) //(T value)
		        System.Int32 local131 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.SalvagestationMenu/InitData>()
		        ulong local132 = 0

		        ..ctor(local130) //(T value)
		        System.Int32 local133 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.PrisonMenu/InitData>()
		        ulong local134 = 0

		        ..ctor(local132) //(T value)
		        System.Int32 local135 = scrollingCombatTextEventPrefab3.Index

		        ProjectM.UI.HUDMenuManager.GoToMenu<ProjectM.UI.UseServantMenu/InitData>()

		        INSN_181D6A5D8:

		        System.String string5 = System.String.Format("MenuType not implemented: {0}", local134) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string5) //(Object message)
		        this.expectedMenuType = local117

		        INSN_181D6A632:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	System.Void ReadFromDisplayClass(ProjectM.InteractSystemHUD/<>c__DisplayClass6_0& displayClass)
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.localCharacter = localCharacter
		ProjectM.InteractSystemHUD <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		EntityCommandBufferSafe entityCommandBuffer = displayClass.entityCommandBuffer
		ProjectM.UI.HUDMenuType expectedMenuType = displayClass.expectedMenuType
		this.expectedMenuType = expectedMenuType
		ProjectM.UI.HUDMenuType currentHUDMenu = displayClass.currentHUDMenu
		this.entityCommandBuffer = entityCommandBuffer
		this.currentHUDMenu = currentHUDMenu
		Unity.Collections.NativeList`1<Unity.Entities.Entity> alliedWaypointList = displayClass.alliedWaypointList
		this.alliedWaypointList = alliedWaypointList
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookup = displayClass.itemLookup
		this.itemLookup = itemLookup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	System.Void WriteToDisplayClass(ProjectM.InteractSystemHUD/<>c__DisplayClass6_0& displayClass)
		displayClass.localCharacter = constant1
		ProjectM.InteractSystemHUD <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		EntityCommandBufferSafe entityCommandBuffer = this.entityCommandBuffer
		ProjectM.UI.HUDMenuType expectedMenuType = this.expectedMenuType
		displayClass.expectedMenuType = expectedMenuType
		ProjectM.UI.HUDMenuType currentHUDMenu = this.currentHUDMenu
		displayClass.entityCommandBuffer = entityCommandBuffer
		displayClass.currentHUDMenu = currentHUDMenu
		Unity.Collections.NativeList`1<Unity.Entities.Entity> alliedWaypointList = this.alliedWaypointList
		displayClass.alliedWaypointList = alliedWaypointList
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookup = this.itemLookup
		displayClass.itemLookup = itemLookup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityOwner> runtime_owner = runtimes.runtime_owner
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.GoToHUDMenu goToHUDMenu = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	System.Void ScheduleTimeInitialize(ProjectM.InteractSystemHUD componentSystem, ProjectM.InteractSystemHUD/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractSystemHUD componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu <>c__DisplayClass_GoToHUDMenu = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_GoToHUDMenu>()
		return


