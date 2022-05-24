Type: <>c__DisplayClass_ShareUnitrecipeJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ShareUnitspawnerRecipesEvent& shareUnitspawnerRecipes, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean isAllies = .IsAllies()

		    if (isAllies != False)
		        ProjectM.ShareUnitrecipeSystem <>4__this = this.<>4__this
		        ulong local11 = 0

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.UnitSpawnerstation>(local11) //(Entity entity)

		        if (boolean2 != False)
		            ProjectM.ShareUnitrecipeSystem <>4__this2 = this.<>4__this

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            System.Boolean boolean3 = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		            if (boolean3 != False)
		                ProjectM.ShareUnitrecipeSystem <>4__this3 = this.<>4__this
		                ulong local20 = 0

		                Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer = <>4__this3.GetBuffer<ProjectM.RefinementstationRecipesBuffer>(local20) //(Entity entity)

		                System.Int32 length = <>4__this3.Length

		                if (length > 0)

		                    ProjectM.RefinementstationRecipesBuffer item = <>4__this3.Item

		                    if (item == 0)

		                        if (this.skipProgressionCheck == local4)
		                            ProjectM.ShareUnitrecipeSystem <>4__this4 = this.<>4__this

		                            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager
		                            ProjectM.ShareUnitrecipeSystem <>4__this5 = this.<>4__this

		                            System.Boolean boolean4 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		                            if (boolean4 == False)
                                        goto INSN_181C203D9
                                    endif
		                        endif
                                

		                        INSN_181C203D9:

		                        <>4__this3.set_Item(local4, item) //(Int32 index, T value)
		                    endif
                            
		                    local4 += 1

		                    System.Int32 length2 = <>4__this3.Length
		                endif
                        
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	System.Void ReadFromDisplayClass(ProjectM.ShareUnitrecipeSystem/<>c__DisplayClass6_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		ProjectM.ShareUnitrecipeSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	System.Void WriteToDisplayClass(ProjectM.ShareUnitrecipeSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		ProjectM.ShareUnitrecipeSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Boolean skipProgressionCheck = this.skipProgressionCheck
		displayClass.skipProgressionCheck = skipProgressionCheck
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.ShareUnitspawnerRecipesEvent shareUnitspawnerRecipesEvent = .For()

		T t = .For()

		ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob <>c__DisplayClass_ShareUnitrecipeJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_ShareUnitrecipeJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_shareUnitspawnerRecipes._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShareUnitrecipeSystem/ProjectM.<>c__DisplayClass_ShareUnitrecipeJob
	System.Void ScheduleTimeInitialize(ProjectM.ShareUnitrecipeSystem componentSystem, ProjectM.ShareUnitrecipeSystem/<>c__DisplayClass6_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		ProjectM.ShareUnitrecipeSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		this.skipProgressionCheck = skipProgressionCheck
		return


