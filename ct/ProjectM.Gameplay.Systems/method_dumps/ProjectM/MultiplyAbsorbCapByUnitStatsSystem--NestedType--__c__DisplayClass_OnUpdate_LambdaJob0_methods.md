Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbsorbBuff& absorbBuff, ProjectM.Buff& buff)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant27
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant27
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant27
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 
		          = .
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant27
		        this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 

		        if (boolean2 == False)
		              = .
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant28
		              = .
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 
		              = .
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant28
		              = .
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 
		              = .
		              = .
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant28
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = 
		            this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = item

		            [instruction error - managed method being called is null]
		            absorbBuff.AbsorbCap = constant28
		        endif
                

		        System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_181BB9FD7
                endif

		        ProjectM.IncreaseAbsorbCapByMaxHealth item2 = .Item

		        T item3 = .Item
		          = .

		        [instruction error - managed method being called is null]
		        absorbBuff.AbsorbCap = 

		        INSN_181BB9FD7:

		        System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_181BBA146
                endif

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181BBA146
                endif
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        ProjectM.SpellTarget componentData = .GetComponentData<ProjectM.SpellTarget>(local17) //(Entity entity)
		        System.Boolean isInteractableSpell = componentData.IsInteractableSpell
		        ulong local21 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (componentData == 0)
                    goto INSN_181BBA122
                endif

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Health>()

		        if (boolean6 == False)
                    goto INSN_181BBA122
                endif

		        [instruction error - managed method being called is null]

		        if (boolean6 == False)
                    goto INSN_181BBA122
                endif

		        [instruction error - managed method being called is null]

		        System.Single single = UnityEngine.Mathf.Max(0.25, local4) //(Single a, Single b)

		        INSN_181BBA122:
		        ProjectM.SiegeWeaponHealth siegeWeaponHealth = this.serverGameSettings.SiegeWeaponHealth

		        System.Single siegeWeaponAbsorbCap = .GetSiegeWeaponAbsorbCap(siegeWeaponHealth) //(SiegeWeaponHealth siegeWeaponHealth)
		        absorbBuff.AbsorbCap = siegeWeaponAbsorbCap

		        INSN_181BBA146:
		        System.Single absorbCap = absorbBuff.AbsorbCap
		        absorbBuff.AbsorbValue = absorbCap

		        System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		        if (boolean7 == False)
                    goto INSN_181BBA1A9
                endif

		        ProjectM.AbsorbCapStackModifier item4 = .Item

		        .set_Item()

		        INSN_181BBA1A9:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MultiplyAbsorbCapByUnitStatsSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MultiplyAbsorbCapByUnitStatsSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbsorbBuff absorbBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MultiplyAbsorbCapByUnitStatsSystem componentSystem, ProjectM.MultiplyAbsorbCapByUnitStatsSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MultiplyAbsorbCapByUnitStatsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnitStats_0 = constant18
		this._ComponentDataFromEntity_UnitStats_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MultiplyAbsorbCapBySpellPower> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.MultiplyAbsorbCapBySpellPower>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1 = constant22
		this._ComponentDataFromEntity_MultiplyAbsorbCapBySpellPower_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IncreaseAbsorbCapByMaxHealth> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.IncreaseAbsorbCapByMaxHealth>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_IncreaseAbsorbCapByMaxHealth_2 = constant26
		this._ComponentDataFromEntity_IncreaseAbsorbCapByMaxHealth_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Health_3 = constant30
		this._ComponentDataFromEntity_Health_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SiegeWeaponAbsorbCapByServerSettings> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.SiegeWeaponAbsorbCapByServerSettings>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_SiegeWeaponAbsorbCapByServerSettings_4 = constant34
		this._ComponentDataFromEntity_SiegeWeaponAbsorbCapByServerSettings_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_SpellTarget_5 = constant37
		this._ComponentDataFromEntity_SpellTarget_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbsorbCapStackModifier> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.AbsorbCapStackModifier>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_AbsorbCapStackModifier_6 = constant39
		this._ComponentDataFromEntity_AbsorbCapStackModifier_6.m_Cache = m_Cache7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MultiplyAbsorbCapByUnitStatsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


