Type: <>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)

		if (constant7 == constant6)
		    ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		      = controller.

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    ProjectM.CustomizationFeatures componentData = <>4__this.GetComponentData<ProjectM.CustomizationFeatures>()
		    ProjectM.Network.RandomizeCustomization2DebugEvent/RndOpt rndOpt = this.opt
		    System.Int32 local9 = rndOpt.value__

		    if (<>4__this == 0)

		        System.Boolean boolean = rndOpt.HasFlag(rndOpt) //(Enum flag)

		        if (boolean == False)
		        else
		            ProjectM.DebugEventsSystem <>4__this2 = this.<>4__this
		            Unity.Mathematics.Random _Rand = <>4__this2._Rand
		            System.UInt32 local14 = _Rand.state
		            System.UInt32 local15 = _Rand.state
		            local15 += local15
		            <>4__this2._Rand = local14
		        endif
                

		        if (local15 != 0)
                    goto INSN_18081EB4C
                endif

		        INSN_18081EB4C:
		        System.Byte femaleFacesCount = this.settings.FemaleFacesCount
		        System.Byte femaleHairsCount = this.settings.FemaleHairsCount
		        System.Byte femaleFeaturesCount = this.settings.FemaleFeaturesCount
		        ProjectM.DebugEventsSystem <>4__this3 = this.<>4__this
		        Unity.Mathematics.Random _Rand2 = <>4__this3._Rand
		        System.UInt32 local26 = _Rand2.state
		        System.UInt32 local27 = _Rand2.state
		        <>4__this3._Rand = local26
		        ProjectM.DebugEventsSystem <>4__this4 = this.<>4__this
		        System.UInt32 local29 = local27 * femaleFacesCount
		        Unity.Mathematics.Random _Rand3 = <>4__this4._Rand
		        System.UInt32 local31 = _Rand3.state
		        System.UInt32 local32 = _Rand3.state
		        <>4__this4._Rand = local31
		        ProjectM.DebugEventsSystem <>4__this5 = this.<>4__this
		        System.UInt32 local34 = local32 * femaleHairsCount
		        Unity.Mathematics.Random _Rand4 = <>4__this5._Rand
		        System.UInt32 local36 = _Rand4.state
		        System.UInt32 local37 = _Rand4.state
		        <>4__this5._Rand = local36
		        ProjectM.DebugEventsSystem <>4__this6 = this.<>4__this
		        System.UInt32 local39 = local37 * femaleFeaturesCount
		        Unity.Mathematics.Random _Rand5 = <>4__this6._Rand
		        System.UInt32 local41 = _Rand5.state
		        System.UInt32 local42 = _Rand5.state
		        <>4__this6._Rand = local41
		        ProjectM.DebugEventsSystem <>4__this7 = this.<>4__this
		        System.UInt32 local44 = local42 * local41
		        Unity.Mathematics.Random _Rand6 = <>4__this7._Rand
		        ProjectM.CharacterCustomizationSettingsComponent settings = this.settings
		        System.UInt32 local47 = _Rand6.state
		        local41 = local47
		        local41 = local47
		        <>4__this7._Rand = local41
		        System.UInt32 local48 = _Rand6.state
		        ProjectM.DebugEventsSystem <>4__this8 = this.<>4__this
		        System.UInt32 local50 = local48 * settings
		        Unity.Mathematics.Random _Rand7 = <>4__this8._Rand
		        System.Byte eyeColorCount = this.settings.EyeColorCount
		        System.UInt32 local53 = _Rand7.state
		        local41 = local53
		        local41 = local53
		        <>4__this8._Rand = local41
		        ProjectM.DebugEventsSystem <>4__this9 = this.<>4__this
		        System.Byte local55 = eyeColorCount * _Rand7
		        Unity.Mathematics.Random _Rand8 = <>4__this9._Rand
		        System.Byte hairColorCount = this.settings.HairColorCount
		        System.UInt32 local58 = _Rand8.state
		        local58. = local58
		        System.UInt32 local59 = _Rand8.state
		        System.UInt32 local60 = local59 * hairColorCount

		        if (local9 != 0)
                    goto INSN_18081ED16
                endif

		        if (this.opt == 128)
                    goto INSN_18081ED1A
                endif

		        INSN_18081ED16:

		        INSN_18081ED1A:

		        if (local9 != 0)
                    goto INSN_18081ED24
                endif

		        if (this.opt == 4)
                    goto INSN_18081ED28
                endif

		        INSN_18081ED24:

		        INSN_18081ED28:

		        if (local9 != 0)
                    goto INSN_18081ED32
                endif

		        if (this.opt == 64)
                    goto INSN_18081ED36
                endif

		        INSN_18081ED32:

		        INSN_18081ED36:

		        if (local9 != 0)
                    goto INSN_18081ED40
                endif

		        if (this.opt == 8)
                    goto INSN_18081ED44
                endif

		        INSN_18081ED40:

		        INSN_18081ED44:

		        if (local9 != 0)
                    goto INSN_18081ED4E
                endif

		        if (this.opt == 32)
                    goto INSN_18081ED51
                endif

		        INSN_18081ED4E:

		        INSN_18081ED51:

		        if (local9 != 0)
                    goto INSN_18081ED5B
                endif

		        if (this.opt == 16)
                    goto INSN_18081ED5F
                endif

		        INSN_18081ED5B:

		        INSN_18081ED5F:

		        if (local9 != 0)
                    goto INSN_18081ED6C
                endif

		        if (this.opt == 256)
                    goto INSN_18081ED70
                endif

		        INSN_18081ED6C:

		        INSN_18081ED70:
		        local60 = local58
		        local58 = local60
		        if (local60 >= local58) local60 = local58
		        local58 = local60
		        if (local60 >= local58) local60 = local58
		        local58 = local60
		        if (local60 >= local58) local60 = local58
		        ProjectM.CharacterCustomizationSettingsComponent settings2 = this.settings
		        local58 = local60
		        System.Byte local63 = settings2.SkintoneColorCount
		        System.Byte local64 = settings2.SkintoneColorCount
		        ProjectM.DebugEventsSystem <>4__this10 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this10.EntityManager

		        <>4__this10.SetComponentData<ProjectM.CustomizationFeatures>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass41_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.Network.RandomizeCustomization2DebugEvent/RndOpt rndOpt = displayClass.opt
		this.opt = rndOpt
		System.Byte femaleHairsCount = displayClass.settings.FemaleHairsCount
		this.settings.FemaleHairsCount = femaleHairsCount
		System.Byte femaleAccessoriesCount = displayClass.settings.FemaleAccessoriesCount
		this.settings.FemaleAccessoriesCount = femaleAccessoriesCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass41_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.Network.RandomizeCustomization2DebugEvent/RndOpt rndOpt = this.opt
		displayClass.opt = rndOpt
		System.Byte femaleHairsCount = this.settings.FemaleHairsCount
		displayClass.settings.FemaleHairsCount = femaleHairsCount
		System.Byte femaleAccessoriesCount = this.settings.FemaleAccessoriesCount
		displayClass.settings.FemaleAccessoriesCount = femaleAccessoriesCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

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

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0 <>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_user._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_RandomizeCustomizationEvent2_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass41_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.Network.RandomizeCustomization2DebugEvent/RndOpt rndOpt = displayClass.opt
		this.opt = rndOpt
		System.Byte femaleHairsCount = displayClass.settings.FemaleHairsCount
		this.settings.FemaleHairsCount = femaleHairsCount
		System.Byte femaleAccessoriesCount = displayClass.settings.FemaleAccessoriesCount
		this.settings.FemaleAccessoriesCount = femaleAccessoriesCount
		return


