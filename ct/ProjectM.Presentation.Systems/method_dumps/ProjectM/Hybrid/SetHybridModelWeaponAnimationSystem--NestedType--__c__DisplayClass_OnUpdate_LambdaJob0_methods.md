Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelWeaponAnimationComponent animationComponent, ProjectM.Hybrid.HybridModel& hybridModel, ProjectM.HybridCurrentEquipment& currentEquipment)
		System.Int32 weaponRunCycle = currentEquipment.WeaponRunCycle
		ulong local5 = 0
		UnityEngine.Animator animator = animationComponent.Animator
		System.Int32 iNTWeaponType = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.INTWeaponType

		System.Int32 integer = animator.GetInteger(iNTWeaponType) //(Int32 id)

		if (integer != weaponRunCycle)
		    UnityEngine.Animator animator2 = animationComponent.Animator

		    UnityEngine.AnimatorStateInfo currentAnimatorStateInfo = .GetCurrentAnimatorStateInfo()
		    System.Single m_Length = currentAnimatorStateInfo.m_Length
		    System.Int32 m_Loop = currentAnimatorStateInfo.m_Loop

		    [instruction error - managed method being called is null]

		    if (integer > 7)
                goto INSN_1821B3A42
            endif
		    m_Loop += constant19
		    UnityEngine.Animator animator3 = animationComponent.Animator
		    System.Int32 floatUnarmedLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatUnarmedLocomotionCycleOffset
		    UnityEngine.Animator animator4 = animationComponent.Animator
		    System.Int32 floatSpearLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSpearLocomotionCycleOffset
		    UnityEngine.Animator animator5 = animationComponent.Animator
		    System.Int32 floatSwordLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSwordLocomotionCycleOffset
		    UnityEngine.Animator animator6 = animationComponent.Animator
		    System.Int32 floatScytheLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatScytheLocomotionCycleOffset
		    UnityEngine.Animator animator7 = animationComponent.Animator
		    System.Int32 floatCrossbowLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatCrossbowLocomotionCycleOffset
		    UnityEngine.Animator animator8 = animationComponent.Animator
		    System.Int32 floatMaceLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatMaceLocomotionCycleOffset
		    UnityEngine.Animator animator9 = animationComponent.Animator
		    System.Int32 floatSlasherLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSlasherLocomotionCycleOffset
		    UnityEngine.Animator animator10 = animationComponent.Animator
		    System.Int32 floatAxeLocomotionCycleOffset = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatAxeLocomotionCycleOffset

		    System.Single float = animator10.GetFloat(floatAxeLocomotionCycleOffset) //(Int32 id)

		    if (weaponRunCycle > 7)
                goto INSN_1821B3A09
            endif
		    animator10 += constant19
		    UnityEngine.Animator animator11 = animationComponent.Animator
		    System.Int32 floatUnarmedLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatUnarmedLocomotionCycleOffset
		    UnityEngine.Animator animator12 = animationComponent.Animator
		    System.Int32 floatSpearLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSpearLocomotionCycleOffset
		    UnityEngine.Animator animator13 = animationComponent.Animator
		    System.Int32 floatSwordLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSwordLocomotionCycleOffset
		    UnityEngine.Animator animator14 = animationComponent.Animator
		    System.Int32 floatScytheLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatScytheLocomotionCycleOffset
		    UnityEngine.Animator animator15 = animationComponent.Animator
		    System.Int32 floatCrossbowLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatCrossbowLocomotionCycleOffset
		    UnityEngine.Animator animator16 = animationComponent.Animator
		    System.Int32 floatMaceLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatMaceLocomotionCycleOffset
		    UnityEngine.Animator animator17 = animationComponent.Animator
		    System.Int32 floatSlasherLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatSlasherLocomotionCycleOffset
		    UnityEngine.Animator animator18 = animationComponent.Animator
		    System.Int32 floatAxeLocomotionCycleOffset2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.FloatAxeLocomotionCycleOffset

		    animator18.SetFloat(floatAxeLocomotionCycleOffset2, float) //(Int32 id, Single value)
		    UnityEngine.Animator animator19 = animationComponent.Animator
		    System.Int32 iNTWeaponType2 = ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem.INTWeaponType

		    animator19.SetInteger(iNTWeaponType2, weaponRunCycle) //(Int32 id, Int32 value)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1821B3A09:
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Hybrid.HybridModel> runtime_hybridModel = runtimes.runtime_hybridModel
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelWeaponAnimationComponent hybridModelWeaponAnimationComponent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)

		    ProjectM.HybridCurrentEquipment hybridCurrentEquipment = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridModelWeaponAnimationComponent, hybridModel, hybridCurrentEquipment) //(HybridModelWeaponAnimationComponent animationComponent, HybridModel& hybridModel, HybridCurrentEquipment& currentEquipment)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(SetHybridModelWeaponAnimationSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.SetHybridModelWeaponAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


