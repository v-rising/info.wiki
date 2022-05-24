Type: TargetInfoParentSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.UI.UIDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3
		ulong local11 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local11
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HideTargetHUD>()
		local12[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local12[1] = componentType2

		[instruction error - managed method being called is null]
		this._HideHUDBuffQuery = constant37

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[6]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CheckOnScreen>()
		local18[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Health>()
		local18[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UI.HealthBarHUD>()
		local18[2] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CharacterHUD>()
		local18[3] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local18[4] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.Exclude<ProjectM.Dead>()
		local18[5] = componentType8

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		this._TargetUnitQuery = constant55

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.EntityQuery _TargetUnitQuery = this._TargetUnitQuery

		Unity.Entities.EntityQueryMask entityQueryMask = .GetEntityQueryMask()
		this._TargetUnitQueryMask = constant59

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local34[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Health>()
		local34[1] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local34[2] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.Exclude<ProjectM.Dead>()
		local34[3] = componentType12

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()
		this._TargetStructureQuery = constant73

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.EntityQuery _TargetStructureQuery = this._TargetStructureQuery

		Unity.Entities.EntityQueryMask entityQueryMask2 = .GetEntityQueryMask()
		this._TargetStructureQueryMask = constant78
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		ProjectM.UI.TargetInfoParent _TargetInfoParent = this._TargetInfoParent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_TargetInfoParent, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.TargetInfoParent _TargetInfoParent2 = this._TargetInfoParent

		    UnityEngine.GameObject gameObject = _TargetInfoParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	System.Void OnUpdate()
		ulong local1 = 0
		ProjectM.UI.TargetInfoParent _TargetInfoParent = this._TargetInfoParent
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_TargetInfoParent, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
                goto INSN_1827C1248
            endif
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI
		      = uIComponents2.
		      = uIComponents2.

		    ProjectM.UI.TargetInfoParent targetInfoParent = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.TargetInfoParent>()
		    this._TargetInfoParent = targetInfoParent
		endif
        

		Unity.Core.TimeData time = base.Time
		ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		Unity.Entities.Entity controlledEntity = _UIDataSystem3.LocalUser.ControlledEntity

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.Picker>(controlledEntity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1827C1182
        endif
		ulong local22 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Picker componentData = this.GetComponentData<ProjectM.Picker>(local22) //(Entity entity)
		  = componentData.

		if (this == 0)
            goto INSN_1827C111A
        endif
		  = componentData.
		System.Single single = componentData.UnitHoverPick.Normal.y

		if (componentData <= 0x4000)
            goto INSN_1827C111A
        endif
		  = componentData.
		ProjectM.UI.UIDataSystem _UIDataSystem4 = this._UIDataSystem
		  = _UIDataSystem4.

		ProjectM.UI.TargetInfoParent/Data data = this.ValidateAndUpdatePickedUnit()
		  = data.
		  = data.

		INSN_1827C111A:

		if (data == 0)
            goto INSN_1827C1182
        endif
		ProjectM.UI.UIDataSystem _UIDataSystem5 = this._UIDataSystem
		  = _UIDataSystem5.

		ProjectM.UI.TargetInfoParent/Data data2 = this.ValidateAndUpdatePickedStructure()

		INSN_1827C1182:
		ProjectM.UI.TargetInfoParent _TargetInfoParent2 = this._TargetInfoParent

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		System.Int32 levelTierMax = this.LevelTierMax
		System.Int32 levelTierAbove2 = this.LevelTierAbove2
		System.Int32 levelTierAbove1 = this.LevelTierAbove1
		System.Int32 levelTierEven = this.levelTierEven
		System.Int32 levelTierLess = this.levelTierLess

		_TargetInfoParent2.UpdateTarget()

		INSN_1827C1248:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	ProjectM.UI.TargetInfoParent/Data ValidateAndUpdatePickedUnit(Unity.Entities.Entity pickedUnit, System.Single time, Unity.Entities.Entity localPlayer, ProjectM.Team localTeam)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local8 = 0
		ulong local11 = 0
		ulong local14 = 0
		System.Int32 88 = 88
		ulong local15 = 0

		System.Boolean boolean = .Matches(local14) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = pickedUnit.EntityManager

		    ProjectM.CharacterHUD componentData = .GetComponentData<ProjectM.CharacterHUD>()
		      = componentData.
		    System.Byte byte0010 = componentData.Name.bytes.offset0016.byte0010
		    System.Byte byte00102 = componentData.Name.bytes.offset0032.byte0010
		    System.Byte byte0058 = componentData.Name.bytes.byte0058
		    System.Int32 int32 = componentData.LocalizedName._b
		    System.Int32 int322 = componentData.LocalizedDesc._b
		    System.Int32 enemyColorTeamIndex = componentData.EnemyColorTeamIndex
		      = componentData.
		    System.Byte byte00103 = componentData.Name.bytes.offset0016.byte0010
		    System.Byte byte00104 = componentData.Name.bytes.offset0032.byte0010
		    System.Byte byte00582 = componentData.Name.bytes.byte0058
		    System.Int32 int323 = componentData.LocalizedName._b
		    System.Int32 int324 = componentData.LocalizedDesc._b
		    System.Int32 enemyColorTeamIndex2 = componentData.EnemyColorTeamIndex

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean2 == False)

		        Unity.Entities.EntityManager entityManager2 = pickedUnit.EntityManager

		        ProjectM.CheckOnScreen componentData2 = .GetComponentData<ProjectM.CheckOnScreen>()
		        System.Single single = componentData2.ScreenPosition.z

		        if (constant40 != 0)
		            System.Single single2 = componentData2.ScreenPosition.z

		            if (constant42 != 0)
		                System.Single single3 = componentData2.ScreenPosition.z

		                if (single3 < 100)
		                    System.Int32 3 = 3

		                    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		                    while (local8 < )
		                        System.Int32 0 = 0

		                        [instruction error - managed method being called is null]

		                        if (local45 == 0)
		                            local8 += 1
		                        endwhile
                                
		                        goto INSN_1827C2454
                                

		                        INSN_1827C2454:

		                        Unity.Entities.EntityManager entityManager3 = pickedUnit.EntityManager

		                        ProjectM.Health componentData3 = .GetComponentData<ProjectM.Health>()
		                        ProjectM.ModifiableFloat maxHealth = componentData3.MaxHealth

		                        Unity.Entities.EntityManager entityManager4 = pickedUnit.EntityManager

		                        ProjectM.UI.HealthBarHUD componentData4 = .GetComponentData<ProjectM.UI.HealthBarHUD>()
		                        System.Single goalHealth = componentData4.GoalHealth

		                        if (local45 != 0)
                                    goto INSN_1827C2523
                                endif

		                        INSN_1827C2523:

		                        System.Single single4 = Unity.Mathematics.math.max()
		                        ulong local65 = 0
		                        ulong local68 = 0

		                        System.Single single5 = Unity.Mathematics.math.clamp(local65, local68, 1) //(Single x, Single a, Single b)
		                        ulong local71 = 0

		                        System.Single single6 = Unity.Mathematics.math.clamp(single5, local71, 1) //(Single x, Single a, Single b)

		                        Unity.Entities.EntityManager entityManager5 = pickedUnit.EntityManager

		                        .SetComponentData<ProjectM.UI.HealthBarHUD>()

		                        System.Boolean boolean3 = pickedUnit.System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()
		                        ulong local81 = 0

		                        .ScheduleTimeInitialize()

		                        pickedUnit.CompleteDependency()
		                          = pickedUnit.
		                        ulong local84 = 0

		                        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		                        if (jobCompilerEnabled == False)
                                    goto INSN_1827C26BF
                                endif
		                         += 8

		                        INSN_1827C26BF:
		                        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		                          = pickedUnit.

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0>()
		                        local8 += 1
		                        ulong local90 = 0

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local81) //(IntPtr markerPtr)

		                        if (constant84 != 0)
                                    goto INSN_1827C3419
                                endif

		                        if (local8 == 0)
                                    goto INSN_1827C279C
                                endif
		                        System.Int32 -1 = 4294967295

		                        INSN_1827C279C:

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        System.Single single7 = Unity.Mathematics.math.max()

		                        Unity.Entities.EntityManager entityManager6 = .EntityManager

		                        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		                        if (boolean4 == False)
                                    goto INSN_1827C2A7F
                                endif

		                        Unity.Entities.EntityManager entityManager7 = .EntityManager

		                        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantPower>()

		                        if (boolean5 != False)
                                    goto INSN_1827C29AD
                                endif

		                        Unity.Entities.EntityManager entityManager8 = .EntityManager

		                        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.UnitLevel>()

		                        if (boolean6 != False)
                                    goto INSN_1827C2986
                                endif

		                        Unity.Entities.EntityManager entityManager9 = .EntityManager

		                        System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		                        if (boolean7 == False)
                                    goto INSN_1827C29DA
                                endif
		                        ulong local109 = 0

		                        System.Single avaragePlayerLevel = ProjectM.UI.GameplayHelper.GetAvaragePlayerLevel()

		                        ..ctor(local109) //(T value)

		                        INSN_1827C2986:

		                        ..ctor(local109) //(T value)

		                        INSN_1827C29AD:

		                        ..ctor(local109) //(T value)

		                        INSN_1827C29DA:

		                        System.Single avaragePlayerLevel2 = ProjectM.UI.GameplayHelper.GetAvaragePlayerLevel()

		                        INSN_1827C2A7F:
		                        System.Boolean local113 = constant121 == 9

		                        System.Boolean isVBlood = ProjectM.CharacterHUDEntryCollection.IsVBlood()

		                        System.Boolean isElite = ProjectM.CharacterHUDEntryCollection.IsElite()
		                        ulong local118 = 0

		                        [instruction error - managed method being called is null]

		                        Unity.Entities.EntityManager entityManager10 = .EntityManager

		                        System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.BloodConsumeSource>()

		                        if (boolean8 != False)
                                    goto INSN_1827C2B54
                                endif

		                        Unity.Entities.EntityManager entityManager11 = .EntityManager

		                        System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		                        if (boolean9 != False)
                                    goto INSN_1827C2B1C
                                endif

		                        INSN_1827C2B1C:

		                        ..ctor()

		                        INSN_1827C2B54:

		                        ..ctor()

		                        Unity.Entities.EntityManager entityManager12 = .EntityManager

		                        System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantConvertable>()

		                        if (boolean10 != False)
                                    goto INSN_1827C2BEF
                                endif

		                        Unity.Entities.EntityManager entityManager13 = .EntityManager

		                        System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantTypeData>()

		                        if (boolean11 == False)
                                    goto INSN_1827C2C5A
                                endif

		                        INSN_1827C2BEF:
		                          = local8.

		                        Unity.Entities.Entity item = .Item

		                        Unity.Entities.EntityManager entityManager14 = .EntityManager

		                        System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantTypeData>(entityManager14, item, local8) //(EntityManager entityManager, Entity entity, T& component)

		                        INSN_1827C2C5A:

		                        Unity.Entities.EntityManager entityManager15 = .EntityManager

		                        ProjectM.Team componentData5 = .GetComponentData<ProjectM.Team>()
		                          = componentData5.

		                        ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		                        Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		                        System.Boolean isAllies = .IsAllies()
		                        ulong local148 = 0

		                        Unity.Entities.EntityManager entityManager16 = .EntityManager

		                        System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>()

		                        if (boolean13 == False)
                                    goto INSN_1827C2E79
                                endif

		                        [instruction error - managed method being called is null]

		                        if (boolean13 != False)
                                    goto INSN_1827C2E79
                                endif

		                        INSN_1827C2E79:

		                        Unity.Entities.EntityManager entityManager17 = .EntityManager

		                        System.Boolean boolean14 = .HasComponent<ProjectM.ServantConnectedCoffin>()

		                        if (boolean14 == False)
                                    goto INSN_1827C2FD1
                                endif

		                        ProjectM.ServantConnectedCoffin component = .GetComponent<ProjectM.ServantConnectedCoffin>()
		                          = component.

		                        System.Boolean boolean15 = .TryGetSyncedEntity(local90) //(Entity& entity)

		                        if (boolean15 == False)
                                    goto INSN_1827C2FD1
                                endif

		                        Unity.Entities.EntityManager entityManager18 = .EntityManager

		                        System.Boolean boolean16 = .HasComponent<ProjectM.ServantCoffinstation>(local90) //(Entity entity)

		                        if (boolean16 == False)
                                    goto INSN_1827C2FD1
                                endif

		                        ProjectM.ServantCoffinstation component2 = .GetComponent<ProjectM.ServantCoffinstation>()
		                        System.Single convertionProgress = component2.ConvertionProgress
		                          = component2.
		                        System.Byte byte00105 = component2.ServantName.bytes.offset0016.byte0010
		                        System.Byte byte00106 = component2.ServantName.bytes.offset0032.byte0010
		                        System.Byte byte00583 = component2.ServantName.bytes.byte0058

		                        INSN_1827C2FD1:
		                        ulong local173 = 0
		                        ulong local174 = 0

		                        ProjectM.UI.TextFilterer textFilterer = ProjectM.UI.TextFilterer.Create()

		                        if (local174 == 0)
                                    goto INSN_1827C3102
                                endif

		                        System.String string = .ToString()

		                        if ( == 0)
                                    goto INSN_1827C308B
                                endif
		                        System.Int64 local181 = 2

		                        System.Int32 int325 = Steamworks.SteamUtils.FilterText()

		                        INSN_1827C308B:
		                        ulong local183 = 0

		                        ..ctor(local90) //(String source)

		                        INSN_1827C3102:
		                        ulong local186 = 0

		                        ..ctor(local90) //(T value)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	System.Boolean TryGetCustomName(Unity.Entities.Entity entity, System.Boolean isAlly, Unity.Collections.FixedString64& result)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>(entityManager, entity, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean == False)
		        result.utf8LengthInBytes = local4
		        result. = local4
		        result.bytes.offset0016.byte0014 = local4
		        result.bytes.offset0032.byte0014 = local4
		    else

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = this.HasComponent<ProjectM.ServantConnectedCoffin>(entity) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.ServantConnectedCoffin component = base.GetComponent<ProjectM.ServantConnectedCoffin>()
		              = component.

		            System.Boolean boolean3 = .TryGetSyncedEntity(local5) //(Entity& entity)

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean4 = this.HasComponent<ProjectM.ServantCoffinstation>(local5) //(Entity entity)

		                if (boolean4 != False)

		                    ProjectM.ServantCoffinstation component2 = base.GetComponent<ProjectM.ServantCoffinstation>()
		                      = component2.
		                    System.Byte byte0010 = component2.ServantName.bytes.offset0032.byte0010
		                    System.Byte byte0058 = component2.ServantName.bytes.byte0058
		                    result.utf8LengthInBytes = byte0010
		                    result. = byte0058
		                    result.bytes.offset0016.byte0014 = byte0010
		                    result.bytes.offset0032.byte0014 = byte0058
		                else
		                    ulong local24 = 0
		                    result.utf8LengthInBytes = local24
		                    result. = local24
		                    result. = local24
		                    result.bytes.offset0016.byte0006 = local24
		                    result.bytes.offset0016.byte0014 = local24
		                    result.bytes.offset0032.byte0006 = local24
		                    result.bytes.offset0032.byte0014 = local24
		                    result.bytes.byte0054 = local24
		                endif
                        
		                return local24



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	ProjectM.UI.TargetInfoParent/Data ValidateAndUpdatePickedStructure(ProjectM.Team localTeam, Unity.Entities.Entity pickedStructure)
		ulong local4 = 0

		System.Boolean boolean = .Matches()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = localTeam.EntityManager

		    ProjectM.PrefabGUID componentData = localTeam.GetComponentData<ProjectM.PrefabGUID>()
		      = localTeam.
		    System.Int32 local12 = componentData.GuidHash

		    ProjectM.ManagedDataRegistry managedDataRegistry = localTeam.ManagedDataRegistry

		    System.Boolean boolean2 = localTeam.TryGet<ProjectM.ManagedBlueprintData>()

		    if (boolean2 != False)
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager2 = localTeam.EntityManager

		        ProjectM.Health componentData2 = localTeam.GetComponentData<ProjectM.Health>(local16) //(Entity entity)
		        ulong local19 = 0

		        Unity.Entities.EntityManager entityManager3 = localTeam.EntityManager

		        ProjectM.Team componentData3 = localTeam.GetComponentData<ProjectM.Team>(local19) //(Entity entity)
		          = localTeam.
		          = componentData3.

		        ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked
		          = pickedStructure.

		        System.Boolean isAllies = localTeam.IsAllies()

		        System.Boolean isNeutral = localTeam.IsNeutral(localTeam) //(Team team)

		        if (isNeutral == False)

		            System.Boolean isUnit = localTeam.IsUnit(localTeam) //(Team team)

		            if (isUnit == False)
		                isUnit = isAllies
		                 += 2
		            else
		            endif
                    

		            ProjectM.UI.TextFilterer textFilterer = ProjectM.UI.TextFilterer.Create()

		            Unity.Entities.EntityManager entityManager4 = localTeam.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>()

		            if (boolean3 == False)
                        goto INSN_1827C1B00
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean3 != False)
                        goto INSN_1827C1B00
                    endif

		            if (isAllies == False)
                        goto INSN_1827C1B00
                    endif

		            System.String string = entityManager4.ToString()

		            if ( == local4)
                        goto INSN_1827C1B2B
                    endif
		            System.Int64 local45 = 2

		            System.Int32 int32 = Steamworks.SteamUtils.FilterText()

		            INSN_1827C1B00:
		              = int32.
		            ulong local47 = 0

		            System.String string2 = StunLocalization.Localization.Get()

		            INSN_1827C1B2B:

		            Unity.Entities.EntityManager entityManager5 = localTeam.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()

		            if (boolean4 == False)
                        goto INSN_1827C1CF7
                    endif
		            ulong local54 = 0

		            Unity.Entities.EntityManager entityManager6 = localTeam.EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>(entityManager6, local54, local47) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean5 == False)
                        goto INSN_1827C1CF7
                    endif
		            ulong local57 = 0

		            Unity.Entities.EntityManager entityManager7 = localTeam.EntityManager

		            System.Boolean boolean6 = localTeam.HasComponent<ProjectM.TeamAllies>(local57) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_1827C1CF7
                    endif
		            ulong local60 = 0

		            Unity.Entities.EntityManager entityManager8 = localTeam.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.TeamAllies> buffer = .GetBuffer<ProjectM.TeamAllies>(local60) //(Entity entity)

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_1827C1CF7
                    endif

		            T item = .Item
		              = .

		            Unity.Entities.EntityManager entityManager9 = localTeam.EntityManager

		            System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.UserTeam>()

		            if (boolean7 == False)
                        goto INSN_1827C1C87
                    endif
		            ulong local68 = 0

		            Unity.Entities.EntityManager entityManager10 = localTeam.EntityManager

		            System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.UserClient>(entityManager10, local68, local4) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean8 != False)
                        goto INSN_1827C1CA3
                    endif

		            INSN_1827C1C87:
		            local4 += 1

		            System.Int32 length2 = entityManager10.Length

		            INSN_1827C1CA3:

		            System.String string3 = System.String.Format("{0} ({1})", string2, length2) //(String format, Object arg0, Object arg1)

		            INSN_1827C1CF7:

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.
		            ulong local84 = 0
		              = local84.
		            ulong local86 = 0

		            [instruction error - managed method being called is null]
		            this. = local75
		            this.m_StatePtr = 0
		            this._HideHUDBuffQuery = local75
		            this._GameDataSystem = 0
		            this._PrefabCollectionSystem = local75
		            this._CachedTeamsChecked.m_DeprecatedAllocator = 0
		            this._TargetUnitQuery.__seqno = local75
		            this._TargetUnitQueryMask.EntityComponentStore = 0
		            this._TargetStructureQuery.__seqno = local75
		            return this
		        endif
                
		    endif
            
		    this. = 0
		    this.m_StatePtr = 0
		    this._HideHUDBuffQuery = 0
		    this._GameDataSystem = 0
		    this._PrefabCollectionSystem = 0
		    this._CachedTeamsChecked.m_DeprecatedAllocator = 0
		    this._TargetUnitQuery.__seqno = 0
		    this._TargetUnitQueryMask.EntityComponentStore = 0
		    this._TargetStructureQuery.__seqno = 0
		    return this
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	System.Void .ctor()
		this.levelTierLess = 5
		this.LevelTierAbove1 = 4294967293
		this.LevelTierAbove2 = 4294967289
		this.LevelTierMax = 4294967286

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbsorbBuff>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>ValidateAndUpdatePickedUnit_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.TargetInfoParentSystem/ProjectM.UI.<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ValidateAndUpdatePickedUnit_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ValidateAndUpdatePickedUnit_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForValidateAndUpdatePickedUnit_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbsorbBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParentSystem
	static System.Void Initialize$<>c__DisplayClass_ValidateAndUpdatePickedUnit_LambdaJob0_RunWithoutJobSystem_0000103F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


