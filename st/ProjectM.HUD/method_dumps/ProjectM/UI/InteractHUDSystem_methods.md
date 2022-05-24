Type: InteractHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3
		ulong local10 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local15 = 0
		this._ServerDebugSettings = constant22

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CachedTeamsChecked = local15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void OnDestroy()
		ProjectM.UI.InteractHUDParent _InteractHUD = this._InteractHUD
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_InteractHUD, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.InteractHUDParent _InteractHUD2 = this._InteractHUD

		    UnityEngine.GameObject gameObject = _InteractHUD2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        

		.Dispose()

		.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int64 local2 = 200
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int64 local6 = 184
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 88 = 88
		ulong local9 = 0
		System.Int64 local10 = 256
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 104 = 104
		ulong local13 = 0
		ProjectM.UI.UIDataSystem local14 = this._UIDataSystem

		if ( != local3)
		    System.Nullable`1<ProjectM.ServerTime> local15 = local14.ServerTime
		else
		    ulong local16 = 0
		endif
        
		ProjectM.UI.InteractHUDParent local17 = this._InteractHUD
		ulong local18 = 0
		ulong local19 = 0

		System.Boolean local20 = UnityEngine.Object.op_Equality(local17, local19) //(Object x, Object y)

		if (local20 == False)
            goto INSN_180CBC653
        endif
		ulong local21 = 0

		Unity.Entities.World local22 = base.World

		ProjectM.UI.CharacterHUDBinderSystem local23 = local22.GetExistingSystem<ProjectM.UI.CharacterHUDBinderSystem>()
		UnityEngine.Transform local24 = local23.EntriesParent
		ulong local25 = 0
		ulong local26 = 0

		System.Boolean local27 = UnityEngine.Object.op_Inequality(local24, local26) //(Object x, Object y)

		if (local27 == False)
            goto INSN_180CBD7B1
        endif
		ProjectM.UI.UIDataSystem local28 = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents local29 = local28.UI
		ulong local30 = 0
		ulong local31 = 0

		System.Boolean local32 = UnityEngine.Object.op_Inequality()

		if (local32 == False)
            goto INSN_180CBD7B1
        endif
		ProjectM.UI.UIDataSystem local33 = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents local34 = local33.UI
		  = local34.

		ProjectM.UI.InteractHUDParent local35 = UnityEngine.Object.Instantiate<ProjectM.UI.InteractHUDParent>()
		this._InteractHUD = local35

		INSN_180CBC653:
		ProjectM.UI.UIDataSystem local36 = this._UIDataSystem
		ulong local37 = 0

		System.Boolean local38 = .HasLocalControlled

		if (local38 == False)
            goto INSN_180CBD7B1
        endif
		ProjectM.UI.UIDataSystem local39 = this._UIDataSystem
		Unity.Entities.Entity local40 = local39.LocalUser.ControlledEntity
		ulong local41 = 0

		Unity.Entities.EntityManager local42 = base.EntityManager

		System.Boolean local43 = EntityManagerExtensions.TryGetComponentData<ProjectM.Interactor>(local42, local40, local13) //(EntityManager entityManager, Entity entity, T& component)

		if (local43 == False)
            goto INSN_180CBD7B1
        endif
		ulong local44 = 0

		Unity.Entities.EntityManager local45 = base.EntityManager

		System.Boolean local46 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Client>()

		if (local46 == False)
            goto INSN_180CBD7B1
        endif
		ulong local47 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription local48 = base.Entities
		ulong local49 = 0
		System.Int32 104 = 104
		ulong local50 = 0

		.ScheduleTimeInitialize(this, local13) //(InteractHUDSystem componentSystem, <>c__DisplayClass9_0& displayClass)
		ulong local51 = 0

		base.CompleteDependency()
		Unity.Entities.EntityQuery local52 = this.<>CheckIfInteracting_entityQuery
		ulong local53 = 0

		System.Boolean local54 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (local54 == False)
            goto INSN_180CBC75A
        endif
		 += 8

		INSN_180CBC75A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate local55 = ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting.s_RunWithoutJobSystemDelegateFieldNoBurst
		ulong local56 = 0
		Unity.Profiling.ProfilerMarker local57 = this.<>CheckIfInteracting_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting>()
		ulong local58 = 0
		ulong local59 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant98 != 0)
            goto INSN_180CBD7DD
        endif
		ulong local60 = 0

		.WriteToDisplayClass(local13) //(<>c__DisplayClass9_0& displayClass)
		ulong local61 = 0

		Unity.Entities.EntityManager local62 = .EntityManager

		System.Boolean local63 = .HasComponent<Unity.Transforms.Translation>(local13) //(Entity entity)

		if (local63 == False)
            goto INSN_180CBC83E
        endif

		if ( != 0)
            goto INSN_180CBC83E
        endif
		ulong local64 = 0

		Unity.Entities.EntityManager local65 = .EntityManager

		System.Boolean local66 = .HasComponent<ProjectM.Dead>(local40) //(Entity entity)
		System.Boolean local67 = local66 == False

		INSN_180CBC83E:
		System.Int64 local68 = 1
		ulong local69 = 0
		ulong local70 = 0
		ulong local71 = 0

		Unity.Entities.EntityManager local72 = .EntityManager

		System.Boolean local73 = ProjectM.AbilityHelpers.TryGetAbilityGroupStateEntityWithEntityManager()

		if (local73 == False)
            goto INSN_180CBC8F8
        endif
		ulong local74 = 0

		Unity.Entities.Entity local75 = .GetSyncedEntityOrNull()
		ulong local76 = 0

		[instruction error - managed method being called is null]

		if (local75 == 0)
            goto INSN_180CBC8F8
        endif
		ulong local77 = 0

		[instruction error - managed method being called is null]

		INSN_180CBC8F8:
		ulong local79 = 0

		[instruction error - managed method being called is null]

		if (constant115 != 0)
            goto INSN_180CBCA24
        endif
		ulong local80 = 0

		Unity.Entities.EntityManager local81 = .EntityManager

		System.Boolean local82 = .HasComponent<ProjectM.InteractAbilityBuffer>(local13) //(Entity entity)

		if (local82 == False)
            goto INSN_180CBCA24
        endif
		ulong local83 = 0

		Unity.Entities.EntityManager local84 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.InteractAbilityBuffer> local85 = .GetBuffer<ProjectM.InteractAbilityBuffer>()

		System.Int32 local87 = .Length

		if (local87 <= 0)
            goto INSN_180CBCA24
        endif

		T local88 = .Item

		if (local88 == 0)
            goto INSN_180CBC9FE
        endif

		T local89 = .Item
		ulong local91 = 0

		[instruction error - managed method being called is null]

		if (local89 != 0)
            goto INSN_180CBCA1D
        endif

		INSN_180CBC9FE:
		local58 += 1

		System.Int32 local92 = .Length

		if (local58 >= local92)
            goto INSN_180CBCA24
        endif

		INSN_180CBCA1D:
		ulong local93 = 0

		INSN_180CBCA24:
		ulong local94 = 0

		Unity.Entities.EntityManager local95 = .EntityManager
		ulong local96 = 0

		System.Boolean local97 = .Exists()

		if (local97 == False)
            goto INSN_180CBCAC3
        endif

		if (local93 == 0)
            goto INSN_180CBCA99
        endif
		ulong local98 = 0

		[instruction error - managed method being called is null]

		if (local97 != False)
            goto INSN_180CBCA99
        endif
		ulong local99 = 0

		Unity.Entities.EntityManager local100 = .EntityManager

		System.Boolean local101 = .HasComponent<Unity.Entities.Disabled>(local13) //(Entity entity)

		if (local101 == False)
            goto INSN_180CBCAC3
        endif

		INSN_180CBCA99:
		ulong local102 = 0

		Unity.Entities.EntityManager local103 = .EntityManager
		ulong local104 = 0
		ulong local105 = 0

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local106 = 0

		INSN_180CBCAC3:
		System.Int64 local107 = 1
		ulong local108 = 0

		if (local93 == 0)
            goto INSN_180CBD6A8
        endif

		if ( == local108)
            goto INSN_180CBCDD0
        endif
		ulong local109 = 0

		Unity.Entities.EntityManager local110 = .EntityManager

		System.Boolean local111 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>(local110, local13, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (local111 == False)
            goto INSN_180CBCDD0
        endif
		local13 += 368

		T local112 = .Value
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
		ulong local113 = 0

		Unity.Mathematics.float3 local114 = .WorldToScreenPoint()
		System.Single local115 = local114.z
		System.Int64 local116 = 1

		.GetKeyInputMap()
		ulong local117 = 0

		UnityEngine.GameObject local118 = .gameObject
		ulong local119 = 0
		ulong local120 = 0

		System.Boolean local121 = UnityEngine.Object.op_Inequality(local3, local120) //(Object x, Object y)
		ulong local122 = 0

		StunShared.UI.UIHelper.SetActive(local118, local121) //(GameObject gameObject, Boolean isActive)
		  = local118.
		ulong local123 = 0

		UnityEngine.GameObject local124 = local118.gameObject
		ulong local125 = 0
		ulong local126 = 0

		System.Boolean local127 = UnityEngine.Object.op_Equality(local3, local126) //(Object x, Object y)
		ulong local128 = 0

		StunShared.UI.UIHelper.SetActive(local124, local127) //(GameObject gameObject, Boolean isActive)
		  = local124.
		ulong local129 = 0

		local124.sprite = local3
		  = local124.
		ulong local130 = 0

		local124.ForceSet(local3) //(String text)
		ulong local131 = 0

		UnityEngine.Transform local132 = local124.transform
		ulong local133 = 0

		[instruction error - managed method being called is null]
		  = local115.
		ulong local134 = 0

		local132.set_position()

		INSN_180CBCDD0:
		ulong local135 = 0
		ulong local136 = 0

		[instruction error - managed method being called is null]
		ulong local137 = 0

		Unity.Entities.EntityManager local138 = .EntityManager

		System.Boolean local139 = EntityManagerExtensions.TryGetComponentData<ProjectM.Interactable>(local138, local13, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (local139 == False)
            goto INSN_180CBCE2A
        endif

		INSN_180CBCE2A:
		ulong local140 = 0

		[instruction error - managed method being called is null]
		ulong local141 = 0

		[instruction error - managed method being called is null]
		  = local139.

		System.Boolean local143 = .TryGetValue()

		if (local143 == False)
            goto INSN_180CBD278
        endif
		ulong local144 = 0

		Unity.Entities.EntityManager local145 = .EntityManager

		System.Boolean local146 = .HasComponent<ProjectM.AbilityTooltipData>(local3) //(Entity entity)

		if (local146 == False)
            goto INSN_180CBD278
        endif
		ulong local147 = 0

		Unity.Entities.EntityManager local148 = .EntityManager

		ProjectM.AbilityTooltipData local149 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(local148, local3) //(EntityManager manager, Entity entity)
		ulong local150 = 0

		Unity.Entities.EntityManager local151 = .EntityManager

		System.Boolean local152 = EntityManagerExtensions.TryGetComponentData<ProjectM.BloodConsumeSource>(local151, local13, local7) //(EntityManager entityManager, Entity entity, T& component)

		if (local152 != False)
            goto INSN_180CBD42C
        endif
		ulong local153 = 0

		Unity.Entities.EntityManager local154 = .EntityManager

		System.Boolean local155 = EntityManagerExtensions.TryGetComponentData<ProjectM.Blood>()

		if (local155 != False)
            goto INSN_180CBD094
        endif
		ulong local156 = 0

		ProjectM.UI.TextFilterer local157 = ProjectM.UI.TextFilterer.Create()
		ulong local159 = 0

		Unity.Entities.EntityManager local160 = .EntityManager

		System.Boolean local161 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>(local160, local13, local11) //(EntityManager entityManager, Entity entity, T& component)

		if (local161 == False)
            goto INSN_180CBD056
        endif
		ulong local162 = 0

		[instruction error - managed method being called is null]

		if (local161 != False)
            goto INSN_180CBD056
        endif
		  = local161.
		StunLocalization.LocalizationKey local163 = local149.Name
		ulong local164 = 0
		System.Int64 local165 = 1

		System.String local166 = StunLocalization.Localization.Get(local163, local165) //(LocalizationKey key, Boolean logIfNotExists)
		ulong local167 = 0

		System.String local168 = .ToString()
		System.Int64 local169 = 2
		System.Int64 local170 = 512

		System.String local171 = .FilterText()

		System.String local172 = System.String.Concat(local166, " (", local171, ")") //(String str0, String str1, String str2, String str3)

		INSN_180CBD056:
		  = local172.
		System.Int32 local173 = local166.m_stringLength
		ulong local174 = 0

		local166.Set()

		INSN_180CBD094:
		ulong local175 = 0

		ProjectM.TeamChecker local176 = ProjectM.TeamChecker.Create()
		System.Int64 local177 = 2
		System.Int32 local178 = local176._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void UpdateInteractUI(Unity.Entities.Entity interactorTarget, System.Single& itemLevel, System.Boolean& isRelic)
		ulong local4 = 0
		ulong local5 = 0
		isRelic.m_value = local4
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		itemLevel.m_value = local5

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Team>()

		    if (boolean2 != False)
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		        ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()

		        System.Boolean isAllies = entityManager2.IsAllies()
		    endif
            
		    ulong local22 = 0

		    ProjectM.UI.TextFilterer textFilterer = ProjectM.UI.TextFilterer.Create()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>(entityManager3, interactorTarget, local22) //(EntityManager entityManager, Entity entity, T& component)
		    System.Int64 local27 = 1

		    if (boolean3 == False)
                goto INSN_180CBDFC0
            endif

		    [instruction error - managed method being called is null]

		    if (boolean3 != False)
                goto INSN_180CBDFC0
            endif

		    if (local27 == 0)
                goto INSN_180CBDFC0
            endif
		    ProjectM.UI.InteractHUDParent _InteractHUD = this._InteractHUD
		    LocalizedText interactNameText = _InteractHUD.InteractNameText

		    System.String string = entityManager3.ToString()

		    System.String string2 = entityManager3.FilterText()

		    interactNameText.ForceSet(string2) //(String text)
		    return

		    INSN_180CBDFC0:

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    System.Boolean boolean4 = .HasComponent<ProjectM.BlueprintData>()

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    if (boolean4 == False)

		        System.Boolean boolean5 = ProjectM.InventoryUtilities.TryGetInventory()

		        if (boolean5 == False)

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            System.Boolean boolean6 = .HasComponent<ProjectM.YieldResourcesOnPickup>()
		            boolean4 = boolean6

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		            if (boolean4 == False)

		                System.Boolean boolean7 = .HasComponent<ProjectM.CharacterHUD>()

		                if (boolean7 != False)

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    ProjectM.CharacterHUD componentData = this.GetComponentData<ProjectM.CharacterHUD>()
		                    ProjectM.UI.InteractHUDParent _InteractHUD2 = this._InteractHUD
		                    System.Byte byte0058 = componentData.Name.bytes.byte0058
		                    LocalizedText interactNameText2 = _InteractHUD2.InteractNameText

		                    interactNameText2.Set()
		                endif
                        

		                Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()

		                System.Int32 length = .Length

		                if (length <= 0)
                            goto INSN_180CBE1AD
                        endif

		                T item = .Item
		                  = .

		                if (constant81 == 6)
                            goto INSN_180CBE16F
                        endif
		                local5 += 1

		                System.Int32 length2 = .Length

		                INSN_180CBE16F:

		                T item2 = .Item
		                  = .

		                ..ctor()

		                INSN_180CBE1AD:
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		                T value = .Value

		                System.Boolean boolean8 = .TryGetValue()

		                if (boolean8 != False)

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.DropTableData>()

		                    if (boolean9 != False)
		                        ulong local70 = 0

		                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                        System.Boolean boolean10 = .HasComponent<ProjectM.DropTableDataBuffer>(local70) //(Entity entity)

		                        if (boolean10 != False)

		                            Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                            Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> buffer2 = .GetBuffer<ProjectM.DropTableDataBuffer>()
		                            ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		                            System.Int32 length3 = .Length

		                            if (length3 > 0)
		                                ulong local79 = 0

		                                T item3 = .Item

		                                System.Boolean boolean11 = .TryGetValue()

		                                if (boolean11 != False)
		                                    ulong local83 = 0

		                                    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                                    System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.ItemData>(entityManager12, local83, local79) //(EntityManager entityManager, Entity entity, T& component)

		                                    if (boolean12 != False)
		                                        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                                        ulong local87 = 0

		                                        ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		                                        System.Boolean boolean13 = .TryGet<ProjectM.ManagedItemData>(local87, local79) //(PrefabGUID prefabGUID, T& component)

		                                        if (boolean13 != False)
		                                            ProjectM.UI.InteractHUDParent _InteractHUD3 = this._InteractHUD
		                                        else
		                                            ProjectM.UI.InteractHUDParent _InteractHUD4 = this._InteractHUD
		                                            LocalizedText interactNameText3 = _InteractHUD4.InteractNameText
		                                            ulong local94 = 0

		                                            [instruction error - managed method being called is null]
		                                            ulong local95 = 0

		                                            [instruction error - managed method being called is null]

		                                            if (_InteractHUD4 != 0)
		                                                ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem
		                                                ulong local97 = 0

		                                                ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem2.ManagedDataRegistry

		                                                System.Boolean boolean14 = .TryGet<ProjectM.ManagedItemData>(local97, local95) //(PrefabGUID prefabGUID, T& component)

		                                                if (boolean14 != False)
                                                            goto INSN_180CBE499
                                                        endif

		                                                System.String string3 = System.String.Format("Could not find ItemDataComponent for {0}", boolean14) //(String format, Object arg0)

		                                                UnityEngine.Debug.LogError(string3) //(Object message)

		                                                INSN_180CBE499:

		                                                System.Boolean boolean15 = string3.TryGetSyncedEntity(local5) //(Entity& entity)

		                                                if (boolean15 == False)
                                                            goto INSN_180CBE577
                                                        endif

		                                                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                                                System.Boolean boolean16 = .HasComponent<ProjectM.Shared.Relic>(local5) //(Entity entity)
		                                                isRelic.m_value = boolean16

		                                                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                                                System.Boolean boolean17 = EntityManagerExtensions.TryGetComponentData<ProjectM.WeaponLevelSource>()

		                                                if (boolean17 != False)
                                                            goto INSN_180CBE56A
                                                        endif

		                                                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                                                System.Boolean boolean18 = EntityManagerExtensions.TryGetComponentData<ProjectM.ArmorLevelSource>()

		                                                if (boolean18 != False)
                                                            goto INSN_180CBE560
                                                        endif

		                                                Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                                                System.Boolean boolean19 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellLevelSource>()

		                                                if (boolean19 == False)
                                                            goto INSN_180CBE577
                                                        endif

		                                                INSN_180CBE560:

		                                                INSN_180CBE56A:
		                                                itemLevel.m_value = constant124

		                                                INSN_180CBE577:

		                                                Unity.Entities.EntityManager entityManager17 = base.EntityManager

		                                                System.Nullable`1<StunLocalization.LocalizationKey> nullable = ProjectM.UI.GameplayHelper.TryGetAsVBloodFromItemName()
		                                                 += 32

		                                                System.Boolean isEmpty = .IsEmpty

		                                                if (isEmpty == False)
                                                            goto INSN_180CBE6BB
                                                        endif
		                                                ProjectM.UI.InteractHUDParent _InteractHUD5 = this._InteractHUD
		                                                System.Int64 local126 = 1
		                                                LocalizedText interactNameText4 = _InteractHUD5.InteractNameText
		                                                StunLocalization.LocalizationKey lKey_VBloodItemName = _InteractHUD5.LKey_VBloodItemName
		                                                StunLocalization.LocalizedKeyValue[] local129 = new StunLocalization.LocalizedKeyValue[1]

		                                                T value2 = .Value

		                                                System.String string4 = StunLocalization.Localization.Get()

		                                                StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		                                                local129[0] = constant164
		                                                local129[0] = local138
		                                                local129[0] = local139
		                                                local129[0] = local140

		                                                interactNameText4.Set(lKey_VBloodItemName, local129) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		                                                INSN_180CBE6BB:
		                                                ProjectM.UI.InteractHUDParent _InteractHUD6 = this._InteractHUD
		                                            endif
                                                    
		                                            LocalizedText interactNameText5 = _InteractHUD6.InteractNameText
		                                            UnityEngine.RectTransform _Rect = _InteractHUD6._Rect

		                                            System.String string5 = StunLocalization.Localization.Get()
		                                            ProjectM.UI.InteractHUDParent _InteractHUD7 = this._InteractHUD

		                                            System.String string6 = .ToString()

		                                            System.String string7 = System.String.Concat(string5, " (", string6, ")") //(String str0, String str1, String str2, String str3)
		                                        endwhile
                                                
		                                        goto INSN_180CBE7D8
                                                

		                                        ProjectM.BlueprintData componentData2 = string5.GetComponentData<ProjectM.BlueprintData>()
		                                        ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem
		                                        ulong local155 = 0

		                                        ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem3.ManagedDataRegistry

		                                        System.Boolean boolean20 = .TryGet<ProjectM.ManagedBlueprintData>()

		                                        if (boolean20 != False)
		                                            ProjectM.UI.InteractHUDParent _InteractHUD8 = this._InteractHUD
		                                            LocalizedText interactNameText6 = _InteractHUD8.InteractNameText
		                                              = local155.

		                                            INSN_180CBE7D8:
		                                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void UpdateZoom()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		if ( != 0)

		    T value = .Value
		    ulong local3 = 0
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

		    if ( > local3)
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

		        [instruction error - managed method being called is null]

		        if (value == 0)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (value != 0)
                    goto INSN_180CBEAF8
                endif

		        if (local3 <= 1)
                    goto INSN_180CBEAFB
                endif

		        INSN_180CBEAF8:
		    endif
            
		endif
        
		ProjectM.UI.InteractHUDParent _InteractHUD = this._InteractHUD
		ProjectM.UI.CharacterHUDSettings zoomSettings = _InteractHUD.ZoomSettings
		UnityEngine.CanvasGroup rootCanvasGroup = _InteractHUD.RootCanvasGroup

		System.Single single = .Evaluate(1) //(Single normalizedZoom)

		rootCanvasGroup.alpha = single
		ProjectM.UI.InteractHUDParent _InteractHUD2 = this._InteractHUD
		UnityEngine.CanvasGroup rootCanvasGroup2 = _InteractHUD2.RootCanvasGroup

		UnityEngine.Transform transform = rootCanvasGroup2.transform
		ProjectM.UI.InteractHUDParent _InteractHUD3 = this._InteractHUD
		ProjectM.UI.CharacterHUDSettings zoomSettings2 = _InteractHUD3.ZoomSettings

		System.Single single2 = .Evaluate(1) //(Single normalizedZoom)

		[instruction error - managed method being called is null]
		  = single2.

		transform.set_localScale()
		ProjectM.UI.InteractHUDParent _InteractHUD4 = this._InteractHUD
		UnityEngine.CanvasGroup rootCanvasGroup3 = _InteractHUD4.RootCanvasGroup

		UnityEngine.Transform transform2 = rootCanvasGroup3.transform

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single3 = up.z
		ProjectM.UI.InteractHUDParent _InteractHUD5 = this._InteractHUD
		ProjectM.UI.CharacterHUDSettings zoomSettings3 = _InteractHUD5.ZoomSettings

		System.Single single4 = .Evaluate(1) //(Single normalizedZoom)

		transform2.set_localPosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CheckIfInteracting_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.InteractHUDSystem/ProjectM.UI.<>c__DisplayClass_CheckIfInteracting.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CheckIfInteracting", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CheckIfInteracting_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCheckIfInteracting_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InteractHUDSystem
	static System.Void Initialize$<>c__DisplayClass_CheckIfInteracting_RunWithoutJobSystem_00000DC2$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


