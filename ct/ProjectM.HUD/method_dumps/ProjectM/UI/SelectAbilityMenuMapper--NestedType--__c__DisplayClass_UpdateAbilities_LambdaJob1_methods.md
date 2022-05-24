Type: <>c__DisplayClass_UpdateAbilities_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Buff& buff, ProjectM.VBloodAbilityReplaceBuff& vBloodReplaceBuff)
		System.Int32 120 = 120
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]

		if (local5 != 0)
		     += 18446744073709551614

		    if (constant11 <= 5)
		         += constant13
		        System.Int64 local10 = 3
		        ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		        ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry
		        ProjectM.PrefabGUID abilityGUID = vBloodReplaceBuff.AbilityGUID

		        System.Boolean boolean = gameDataSystem.TryGet<ProjectM.ManagedAbilityGroupData>(abilityGUID, local6) //(PrefabGUID prefabGUID, T& component)

		        if (boolean != False)
		              = abilityGUID.
		              = abilityGUID.
		            ProjectM.PrefabGUID abilityGUID2 = vBloodReplaceBuff.AbilityGUID
		            ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		            System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data> _SelectedVBloodAbilitiesCache = <>4__this._SelectedVBloodAbilitiesCache

		            _SelectedVBloodAbilitiesCache.set_Item(local10, local6) //(Int32 index, T value)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 displayClass)
		Unity.Entities.Entity characterEntity = displayClass.characterEntity
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.characterEntity = characterEntity
		this.gameDataSystem = gameDataSystem
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 displayClass)
		displayClass.characterEntity = constant2
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_181B52532
        endif

		ProjectM.Buff buff = runtimes.For(local5) //(Int32 i)

		ProjectM.VBloodAbilityReplaceBuff vBloodAbilityReplaceBuff = .For(local5) //(Int32 i)

		this.OriginalLambdaBody(buff, vBloodAbilityReplaceBuff) //(Buff& buff, VBloodAbilityReplaceBuff& vBloodReplaceBuff)
		local5 += 1

		INSN_181B52532:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.SelectAbilityMenuMapper componentSystem, ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SelectAbilityMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass27_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1 <>c__DisplayClass_UpdateAbilities_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1>()
		return


