Type: <>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)

		if (constant6 == constant5)
		      = controller.
		    ulong local5 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (constant5 == 0)
		        ProjectM.DebugEventsSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        ProjectM.CustomizationFeatures componentData = .GetComponentData<ProjectM.CustomizationFeatures>()

		        if (this.options == constant11)
		        else
		            ProjectM.DebugEventsSystem <>4__this2 = this.<>4__this
		            Unity.Mathematics.Random _Rand = <>4__this2._Rand
		            System.UInt32 local13 = _Rand.state
		            System.UInt32 local14 = _Rand.state
		            local14 += local14
		            <>4__this2._Rand = local13
		        endif
                
		        ProjectM.DebugEventsSystem <>4__this3 = this.<>4__this

		        if (local14 != 0)
                    goto INSN_18081F431
                endif

		        INSN_18081F431:
		        System.Byte femaleFacesCount = this.settings.FemaleFacesCount
		        Unity.Mathematics.Random _Rand2 = <>4__this3._Rand
		        System.UInt32 local19 = _Rand2.state
		        System.UInt32 local20 = _Rand2.state
		        local13 = local19
		        local13 = local19
		        <>4__this3._Rand = local13
		        ProjectM.DebugEventsSystem <>4__this4 = this.<>4__this
		        System.UInt32 local22 = local20 * femaleFacesCount

		        if (local14 != 0)
                    goto INSN_18081F47B
                endif

		        INSN_18081F47B:
		        System.Byte femaleHairsCount = this.settings.FemaleHairsCount
		        Unity.Mathematics.Random _Rand3 = <>4__this4._Rand
		        System.UInt32 local26 = _Rand3.state
		        System.UInt32 local27 = _Rand3.state
		        <>4__this4._Rand = local26
		        ProjectM.DebugEventsSystem <>4__this5 = this.<>4__this
		        System.UInt32 local29 = local27 * femaleHairsCount

		        if (local14 != 0)
                    goto INSN_18081F4C4
                endif

		        INSN_18081F4C4:
		        System.Byte femaleFeaturesCount = this.settings.FemaleFeaturesCount
		        Unity.Mathematics.Random _Rand4 = <>4__this5._Rand
		        System.UInt32 local33 = _Rand4.state
		        <>4__this5._Rand = local33
		        System.UInt32 local34 = _Rand4.state
		        ProjectM.DebugEventsSystem <>4__this6 = this.<>4__this
		        System.UInt32 local36 = local34 * femaleFeaturesCount

		        if (local14 != 0)
                    goto INSN_18081F50E
                endif

		        INSN_18081F50E:
		        System.Byte femaleAccessoriesCount = this.settings.FemaleAccessoriesCount
		        Unity.Mathematics.Random _Rand5 = <>4__this6._Rand
		        System.UInt32 local40 = _Rand5.state
		        <>4__this6._Rand = local40
		        ProjectM.DebugEventsSystem <>4__this7 = this.<>4__this
		        Unity.Mathematics.Random _Rand6 = <>4__this7._Rand
		        ProjectM.CharacterCustomizationSettingsComponent settings = this.settings
		        System.UInt32 local44 = _Rand6.state
		        <>4__this7._Rand = local44
		        ProjectM.DebugEventsSystem <>4__this8 = this.<>4__this
		        Unity.Mathematics.Random _Rand7 = <>4__this8._Rand
		        System.Byte eyeColorCount = this.settings.EyeColorCount
		        System.UInt32 local48 = _Rand7.state
		        <>4__this8._Rand = local48
		        ProjectM.DebugEventsSystem <>4__this9 = this.<>4__this
		        Unity.Mathematics.Random _Rand8 = <>4__this9._Rand
		        System.UInt32 local52 = _Rand8.state
		        local48 = local52
		        local48 = local52
		        ProjectM.CharacterCustomizationSettingsComponent local53 = settings * _Rand6
		        <>4__this9._Rand = local48
		        System.Byte local54 = eyeColorCount * _Rand7
		        local54 = local51
		        System.Byte local55 = local54 * _Rand8
		        System.UInt32 local56 = _Rand5.state
		        System.UInt32 local57 = local56 * femaleAccessoriesCount
		        ProjectM.DebugEventsSystem <>4__this10 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this10.EntityManager

		        .SetComponentData<ProjectM.CustomizationFeatures>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass40_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.Network.RandomizeCustomizationDebugEvent/RandomizeOptions options = displayClass.options
		this.options = options
		System.Byte femaleHairsCount = displayClass.settings.FemaleHairsCount
		this.settings.FemaleHairsCount = femaleHairsCount
		System.Byte femaleAccessoriesCount = displayClass.settings.FemaleAccessoriesCount
		this.settings.FemaleAccessoriesCount = femaleAccessoriesCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass40_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.Network.RandomizeCustomizationDebugEvent/RandomizeOptions options = this.options
		displayClass.options = options
		System.Byte femaleHairsCount = this.settings.FemaleHairsCount
		displayClass.settings.FemaleHairsCount = femaleHairsCount
		System.Byte femaleAccessoriesCount = this.settings.FemaleAccessoriesCount
		displayClass.settings.FemaleAccessoriesCount = femaleAccessoriesCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		if (constant1 == 0)
		endif
        
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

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

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0 <>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_user._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass40_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.Network.RandomizeCustomizationDebugEvent/RandomizeOptions options = displayClass.options
		this.options = options
		System.Byte femaleHairsCount = displayClass.settings.FemaleHairsCount
		this.settings.FemaleHairsCount = femaleHairsCount
		System.Byte femaleAccessoriesCount = displayClass.settings.FemaleAccessoriesCount
		this.settings.FemaleAccessoriesCount = femaleAccessoriesCount
		return


