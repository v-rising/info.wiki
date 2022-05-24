Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefab& registerPrefab)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 96 = 96

		ProjectM.PrefabGUID item = .Item
		System.Int32 local13 = item.GuidHash

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Int32 length = .Length

		    if (length > 0)
		        System.Int64 local20 = 0x38000000

		        ProjectM.BlueprintRequirementBuffer item3 = .Item

		        if (item3 == 1)
		            Unity.Mathematics.half buildCostModifier = this.balanceSettings.BuildCostModifier
		            System.UInt16 local23 = buildCostModifier.value
		            local20 += local23

		            if (local23 != constant90)
                        goto INSN_181F4434F
                    endif
		        endif
                
		        Unity.Mathematics.half buildCostModifier2 = this.balanceSettings.BuildCostModifier
		        System.UInt16 local25 = buildCostModifier2.value
		        local20 += local25
		          =  * .

		        .set_Item(local3, item3) //(Int32 index, T value)

		        INSN_181F4434F:
		        local3 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_181F44550
            endif

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_181F44550
            endif
		    System.Int64 local31 = 0x38000000

		    ProjectM.ItemRepairBuffer item5 = .Item

		    if (item5 != 1)
                goto INSN_181F4448A
            endif
		    Unity.Mathematics.half buildCostModifier3 = this.balanceSettings.BuildCostModifier
		    System.UInt16 local34 = buildCostModifier3.value
		    local31 += local34

		    if (local34 != constant109)
                goto INSN_181F4452D
            endif

		    INSN_181F4448A:
		    Unity.Mathematics.half repairCostModifier = this.balanceSettings.RepairCostModifier
		    System.UInt16 local36 = repairCostModifier.value
		    local34 = local36
		    local31 += local36
		      =  * .

		    local36.set_Item(local3, item5) //(Int32 index, T value)

		    INSN_181F4452D:
		    local3 += 1

		    System.Int32 length4 = local36.Length

		    INSN_181F44550:

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_181F44637
            endif

		    Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_181F44637
            endif
		    Unity.Collections.NativeList`1<ProjectM.PrefabGUID> refinementstationRecipes = this.refinementstationRecipes

		    ProjectM.RefinementstationRecipesBuffer item7 = .Item
		    ProjectM.PrefabGUID local44 = item7.RecipeGuid

		    System.Boolean boolean4 = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.PrefabGUID, ProjectM.PrefabGUID>(refinementstationRecipes, local44) //(NativeList`1 list, U value)

		    if (boolean4 != False)
                goto INSN_181F44618
            endif

		    ProjectM.RefinementstationRecipesBuffer item8 = .Item

		    .Add(local3) //(T& value)

		    INSN_181F44618:
		    local3 += 1

		    System.Int32 length6 = .Length

		    INSN_181F44637:

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_181F4471F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item9 = .Item

		    System.Int32 length7 = .Length

		    if (length7 <= 0)
                goto INSN_181F4471F
            endif
		    Unity.Collections.NativeList`1<ProjectM.PrefabGUID> workstationRecipes = this.workstationRecipes

		    ProjectM.WorkstationRecipesBuffer item10 = .Item
		    ProjectM.PrefabGUID local53 = item10.RecipeGuid

		    System.Boolean boolean6 = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.PrefabGUID, ProjectM.PrefabGUID>(workstationRecipes, local53) //(NativeList`1 list, U value)

		    if (boolean6 != False)
                goto INSN_181F446FC
            endif

		    ProjectM.WorkstationRecipesBuffer item11 = .Item

		    .Add(local3) //(T& value)

		    INSN_181F446FC:
		    local3 += 1

		    System.Int32 length8 = .Length

		    INSN_181F4471F:

		    System.Boolean boolean7 = .HasComponent()

		    if (boolean7 == False)
                goto INSN_181F447CA
            endif

		    Unity.Entities.DynamicBuffer`1<T> item12 = .Item

		    System.Int32 length9 = .Length

		    if (length9 <= 0)
                goto INSN_181F447CA
            endif

		    ProjectM.RecipeOutputBuffer item13 = .Item
		    ProjectM.PrefabGUID local61 = item13.Guid

		    .Add(local61, local13) //(TKey key, TValue item)
		    local3 += 1

		    System.Int32 length10 = .Length

		    INSN_181F447CA:

		    System.Boolean boolean8 = .HasComponent()

		    if (boolean8 == False)
                goto INSN_181F448C7
            endif

		    T item14 = .Item
		    Unity.Mathematics.half garlicAreaStrengthModifier = this.balanceSettings.GarlicAreaStrengthModifier
		      = .
		    System.UInt16 local66 = garlicAreaStrengthModifier.value
		    System.Int64 local68 = 0x38000000
		    local68 += local66
		      =  * .

		    .set_Item()

		    INSN_181F448C7:

		    System.Boolean boolean9 = .HasComponent()

		    if (boolean9 == False)
                goto INSN_181F44AC8
            endif

		    Unity.Entities.DynamicBuffer`1<T> item15 = .Item

		    System.Int32 length11 = .Length

		    if (length11 <= 0)
                goto INSN_181F44AC8
            endif
		    System.Int64 local74 = 0x38000000

		    T item16 = .Item
		    Unity.Mathematics.half holyAreaStrengthModifier = this.balanceSettings.HolyAreaStrengthModifier
		    System.UInt16 local77 = holyAreaStrengthModifier.value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    local74 += local77
		      =  * .

		    local77.set_Item(local3, local77) //(Int32 index, T value)
		    local3 += 1

		    System.Int32 length12 = local77.Length

		    INSN_181F44AC8:

		    System.Boolean boolean10 = .HasComponent()

		    if (boolean10 == False)
                goto INSN_181F44C59
            endif

		    T item17 = .Item
		    Unity.Mathematics.half silverStrengthModifier = this.balanceSettings.SilverStrengthModifier
		    System.UInt16 local82 = silverStrengthModifier.value
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      =  * .

		    .set_Item()

		    INSN_181F44C59:

		    System.Boolean boolean11 = .HasComponent()

		    if (boolean11 == False)
                goto INSN_181F44E84
            endif

		    T item18 = .Item
		    Unity.Mathematics.half sunDamageModifier = this.balanceSettings.SunDamageModifier
		    System.UInt16 local87 = sunDamageModifier.value
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (local87 == constant207)
                goto INSN_181F44E46
            endif
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item19 = .Item

		    .Set()

		    INSN_181F44E46:

		    .set_Item()

		    INSN_181F44E84:

		    System.Boolean boolean12 = .HasComponent()

		    if (boolean12 == False)
                goto INSN_181F45356
            endif
		    ProjectM.GameTimeModifiers/StructData gameTime = this.balanceSettings.GameTime
		    Unity.Mathematics.half local94 = gameTime.DayDurationInSeconds
		    System.UInt16 local95 = local94.value
		    System.Int64 local96 = 0x38000000
		    local96 += local94

		    T item20 = local95.Item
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

		    ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetupServerSettings/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.BlueprintRequirementBuffer> getBlueprintRequirements = displayClass.getBlueprintRequirements
		  = displayClass.
		this.getBlueprintRequirements = getBlueprintRequirements
		this. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer> getItemRepairCost = displayClass.getItemRepairCost
		  = displayClass.
		this.getItemRepairCost = getItemRepairCost
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.RefinementstationRecipesBuffer> getRefinementstationRecipesBuffer = displayClass.getRefinementstationRecipesBuffer
		this.getRefinementstationRecipesBuffer = getRefinementstationRecipesBuffer
		this. = 
		  = displayClass.
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> refinementstationRecipes = displayClass.refinementstationRecipes
		this.refinementstationRecipes = refinementstationRecipes
		Unity.Entities.BufferFromEntity`1<ProjectM.WorkstationRecipesBuffer> getWorkstationRecipesBuffer = displayClass.getWorkstationRecipesBuffer
		this.getWorkstationRecipesBuffer = getWorkstationRecipesBuffer
		this. = 
		  = displayClass.
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> workstationRecipes = displayClass.workstationRecipes
		this.workstationRecipes = workstationRecipes
		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> getRecipeOutputs = displayClass.getRecipeOutputs
		this.getRecipeOutputs = getRecipeOutputs
		this. = 
		  = displayClass.
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> itemToRecipeMap = displayClass.itemToRecipeMap
		this.itemToRecipeMap = itemToRecipeMap
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this.getFloatModifications = getFloatModifications
		this. = 
		this.overrideVBloodSettings = getFloatModifications
		this.overrideVBloodSettings = 
		this.overrideVBloodSettings = getFloatModifications
		this.overrideVBloodSettings = 
		this.overrideVBloodSettings = getFloatModifications
		this.overrideVBloodSettings = 
		this.overrideVBloodSettings = getFloatModifications
		this.overrideVBloodSettings = 
		Unity.Entities.BufferFromEntity`1<ProjectM.ModifyUnitStatBuff_DOTS> getStatModifications = displayClass.getStatModifications
		  = displayClass.
		this.getStatModifications = getStatModifications
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetupServerSettings/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getBlueprintRequirements = constant1
		displayClass. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer> getItemRepairCost = this.getItemRepairCost
		  = this.
		displayClass.getItemRepairCost = getItemRepairCost
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.RefinementstationRecipesBuffer> getRefinementstationRecipesBuffer = this.getRefinementstationRecipesBuffer
		displayClass.getRefinementstationRecipesBuffer = getRefinementstationRecipesBuffer
		displayClass. = 
		  = this.
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> refinementstationRecipes = this.refinementstationRecipes
		displayClass.refinementstationRecipes = refinementstationRecipes
		Unity.Entities.BufferFromEntity`1<ProjectM.WorkstationRecipesBuffer> getWorkstationRecipesBuffer = this.getWorkstationRecipesBuffer
		displayClass.getWorkstationRecipesBuffer = getWorkstationRecipesBuffer
		displayClass. = 
		  = this.
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> workstationRecipes = this.workstationRecipes
		displayClass.workstationRecipes = workstationRecipes
		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> getRecipeOutputs = this.getRecipeOutputs
		displayClass.getRecipeOutputs = getRecipeOutputs
		displayClass. = 
		  = this.
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> itemToRecipeMap = this.itemToRecipeMap
		displayClass.itemToRecipeMap = itemToRecipeMap
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = 
		displayClass.overrideVBloodSettings = getFloatModifications
		displayClass.overrideVBloodSettings = 
		displayClass.overrideVBloodSettings = getFloatModifications
		displayClass.overrideVBloodSettings = 
		displayClass.overrideVBloodSettings = getFloatModifications
		displayClass.overrideVBloodSettings = 
		displayClass.overrideVBloodSettings = getFloatModifications
		displayClass.overrideVBloodSettings = 
		Unity.Entities.BufferFromEntity`1<ProjectM.ModifyUnitStatBuff_DOTS> getStatModifications = this.getStatModifications
		  = this.
		displayClass.getStatModifications = getStatModifications
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RegisterPrefab registerPrefab = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetupServerSettings componentSystem, ProjectM.SetupServerSettings/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetupServerSettings componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant25
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataServer>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Script_GarlicAreaDebuff_DataServer_1 = constant29
		this._ComponentDataFromEntity_Script_GarlicAreaDebuff_DataServer_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HolyAreaDebuff> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.HolyAreaDebuff>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_HolyAreaDebuff_2 = constant32
		this._ComponentDataFromEntity_HolyAreaDebuff_2.m_Cache = m_Cache3

		Unity.Entities.BufferFromEntity`1<ProjectM.DealDamageOnGameplayEvent> bufferFromEntity = .GetBufferFromEntity<ProjectM.DealDamageOnGameplayEvent>()
		  = bufferFromEntity.
		this._BufferFromEntity_DealDamageOnGameplayEvent_3 = constant35
		this. = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataServer> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Gameplay.Scripting.Script_SilverDebuff_DataServer>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Script_SilverDebuff_DataServer_4 = constant38
		this._ComponentDataFromEntity_Script_SilverDebuff_DataServer_4.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TakeDamageInSun> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.TakeDamageInSun>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_TakeDamageInSun_5 = constant41
		this._ComponentDataFromEntity_TakeDamageInSun_5.m_Cache = m_Cache5

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_FloatModificationBuffer_6 = constant44
		this. = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DayNightCycle> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.DayNightCycle>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_DayNightCycle_7 = constant47
		this._ComponentDataFromEntity_DayNightCycle_7.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitLevel> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.UnitLevel>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_UnitLevel_8 = constant48
		this._ComponentDataFromEntity_UnitLevel_8.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_UnitStats_9 = constant54
		this._ComponentDataFromEntity_UnitStats_9.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VBloodConsumeSource> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.VBloodConsumeSource>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_VBloodConsumeSource_10 = constant57
		this._ComponentDataFromEntity_VBloodConsumeSource_10.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_Health_11 = constant60
		this._ComponentDataFromEntity_Health_11.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantData> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.ServantData>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		this._ComponentDataFromEntity_ServantData_12 = constant63
		this._ComponentDataFromEntity_ServantData_12.m_Cache = m_Cache11

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Energy> componentDataFromEntity12 = .GetComponentDataFromEntity<ProjectM.Energy>()
		Unity.Entities.LookupCache m_Cache12 = componentDataFromEntity12.m_Cache
		this._ComponentDataFromEntity_Energy_13 = constant67
		this._ComponentDataFromEntity_Energy_13.m_Cache = m_Cache12

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equippable> componentDataFromEntity13 = .GetComponentDataFromEntity<ProjectM.Equippable>()
		Unity.Entities.LookupCache m_Cache13 = componentDataFromEntity13.m_Cache
		this._ComponentDataFromEntity_Equippable_14 = constant69
		this._ComponentDataFromEntity_Equippable_14.m_Cache = m_Cache13
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000CBA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


