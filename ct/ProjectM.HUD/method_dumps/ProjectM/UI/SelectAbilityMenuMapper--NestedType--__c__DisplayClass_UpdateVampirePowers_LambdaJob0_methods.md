Type: <>c__DisplayClass_UpdateVampirePowers_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.VBloodShapeshiftData& vBloodData, ProjectM.PrefabGUID& prefabGuid)
		ulong local3 = 0
		ulong local6 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.ManagedAbilityGroupData>()

		if (boolean != False)

		    if (constant16 != 0x6169F957)
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean2 = ProjectM.ProgressionUtility.HasUnlockedShapeshift()

		        if (boolean2 == False)
		        endif
                
		          = local3.

		        if (boolean2 != False)
                    goto INSN_181B53578
                endif
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this2 = this.<>4__this
		        ProjectM.UI.SelectShapeshiftTab _SelectShapeshiftTab = <>4__this2._SelectShapeshiftTab
		        UnityEngine.Sprite unknownVBloodAbilityIcon = _SelectShapeshiftTab.UnknownVBloodAbilityIcon

		        INSN_181B53578:
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this3 = this.<>4__this
		        ProjectM.UI.SelectShapeshiftTab _SelectShapeshiftTab2 = <>4__this3._SelectShapeshiftTab

		        [instruction error - managed method being called is null]
		          = local3.
		        ulong local22 = 0
		        ulong local23 = 0
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this4 = this.<>4__this
		        System.Int64 local28 = 32
		        ProjectM.UI.SelectAbilityMenu _Menu = <>4__this4._Menu
		        ProjectM.DefaultUnlockedProgressionAuthoring defaultProgression = _Menu.DefaultProgression
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionShapeshifts = defaultProgression.DefaultUnlockedProgressionShapeshifts

		        if (local3 >= )
                    goto INSN_181B5371D
                endif
		        ProjectM.UI.SelectAbilityMenu _Menu2 = <>4__this4._Menu
		        ProjectM.DefaultUnlockedProgressionAuthoring defaultProgression2 = _Menu2.DefaultProgression
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionShapeshifts2 = defaultProgression2.DefaultUnlockedProgressionShapeshifts
		        ulong local35 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = defaultUnlockedProgressionShapeshifts2._items
		         local37 = _items[local28]

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (_items != 0)
                    goto INSN_181B5371A
                endif
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this5 = this.<>4__this
		        local3 += 1
		        local28 += 8

		        INSN_181B5371A:

		        INSN_181B5371D:
		        System.Int64 local42 = 1
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this6 = this.<>4__this

		        if (local42 != 0)
                    goto INSN_181B5374B
                endif
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data> _OtherVampirePowersCache = <>4__this6._OtherVampirePowersCache

		        INSN_181B5374B:
		          = _OtherVampirePowersCache.

		        _OtherVampirePowersCache.Add()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass25_0 displayClass)
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Entities.Entity userEntity = displayClass.userEntity
		this.userEntity = userEntity
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass25_0 displayClass)
		displayClass.gameDataSystem = constant1
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Entities.Entity userEntity = this.userEntity
		displayClass.userEntity = userEntity
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.VBloodShapeshiftData vBloodShapeshiftData = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.SelectAbilityMenuMapper componentSystem, ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass25_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SelectAbilityMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass25_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0 <>c__DisplayClass_UpdateVampirePowers_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0>()
		return


