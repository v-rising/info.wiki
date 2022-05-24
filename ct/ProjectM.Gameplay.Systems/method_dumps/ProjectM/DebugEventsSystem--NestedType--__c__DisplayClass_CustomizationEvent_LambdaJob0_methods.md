Type: <>c__DisplayClass_CustomizationEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)

		if (constant6 == constant5)
		    ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		      = controller.

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    ProjectM.CustomizationFeatures componentData = .GetComponentData<ProjectM.CustomizationFeatures>()
		    ProjectM.CustomizationCategoryEnum category = this.category

		    if (category == constant10)
		        System.Byte index = this.index
		    else

		        if (category == constant11)
		            System.Byte index2 = this.index
		        else

		            if (category == constant12)
		                System.Byte index3 = this.index
		            else

		                if (category == constant13)
		                    System.Byte index4 = this.index
		                else

		                    if (category == constant14)
		                        System.Byte index5 = this.index
		                    else

		                        if (category == constant15)
		                            System.Byte index6 = this.index
		                        else

		                            if (category == constant16)
		                                System.Byte index7 = this.index
		                            else

		                                if (category == constant17)
		                                    System.Byte index8 = this.index
		                                endif
                                        
		                                ProjectM.DebugEventsSystem <>4__this2 = this.<>4__this

		                                Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		                                .SetComponentData<ProjectM.CustomizationFeatures>()
		                            endif
                                    
		                            return
		                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass39_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.CustomizationCategoryEnum category = displayClass.category
		this.category = category
		System.Byte index = displayClass.index
		this.index = index
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass39_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.CustomizationCategoryEnum category = this.category
		displayClass.category = category
		System.Byte index = this.index
		displayClass.index = index
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0 <>c__DisplayClass_CustomizationEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_CustomizationEvent_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_user._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_CustomizationEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass39_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.CustomizationCategoryEnum category = displayClass.category
		this.category = category
		System.Byte index = displayClass.index
		this.index = index
		return


