Type: SetHybridModelAnimationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Boolean logNewAnimations = ProjectM.Hybrid.HybridModelAnimationComponent.LogNewAnimations

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(local7, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant16 == 0)

		    [instruction error - managed method being called is null]
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	static System.Boolean TryFindClip(ProjectM.Hybrid.HybridModelAnimationComponent animationComponent, System.String animationName, ProjectM.Hybrid.SetHybridModelAnimationSystem/ClipData& clipData)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isOverriddenClip = ProjectM.Hybrid.SetHybridModelAnimationSystem.IsOverriddenClip(animationComponent, animationName, local3) //(HybridModelAnimationComponent animationComponent, String animationName, ClipData& overriddenClipData)

		if (isOverriddenClip == False)
		    ProjectM.AnimationCollection animationCollection = animationComponent.AnimationCollection
		    ProjectM.AnimationCollection/AnimationArray animationClips = animationCollection.AnimationClips

		    System.Collections.Generic.IEnumerator`1<ProjectM.AnimationCollection/Animation> enumerator = animationClips.GetEnumerator()

		    if (enumerator == 0)
                goto INSN_18141C90C
            endif

		    [instruction error - managed method being called is null]

		    if (enumerator != 0)
		    endwhile
            
		    goto INSN_18141CB0A
            
		    clipData.Clip = 0
		    clipData.EndStance = 0
		    clipData.LockDominantFootOnExit = 0
		    clipData.MountedSpineIK = 0
		    clipData.MountedLeftArmIK = 0
		    clipData.MountedRightArmIK = 0
		    local4 += 1

		    INSN_18141C90C:
		    local4 += 1

		    if (enumerator == 0)
                goto INSN_18141C952
            endif

		    INSN_18141C952:

		    if (constant24 != 0)
                goto INSN_18141CB10
            endif

		    if (local4 == 0)
                goto INSN_18141C973
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 315)
                goto INSN_18141CAF7
            endif

		    INSN_18141C973:
		    ulong local18 = 0
		    return local18
		endif
        
		clipData.Clip = local3
		ProjectM.AnimationCollection animationCollection2 = animationComponent.AnimationCollection
		ProjectM.AnimationCollection/AnimationArray animationClips2 = animationCollection2.AnimationClips

		System.Collections.Generic.IEnumerator`1<ProjectM.AnimationCollection/Animation> enumerator2 = animationClips2.GetEnumerator()

		if (enumerator2 == 0)
            goto INSN_18141CA90
        endif

		[instruction error - managed method being called is null]

		if (enumerator2 != 0)
		endwhile
        
		goto INSN_18141CB2D
        
		clipData.EndStance = 0
		clipData.LockDominantFootOnExit = 0
		clipData.MountedSpineIK = 0
		clipData.MountedLeftArmIK = 0
		clipData.MountedRightArmIK = 0
		local4 += 1

		INSN_18141CA90:
		local4 += 1

		if (enumerator2 == 0)
            goto INSN_18141CAD6
        endif

		INSN_18141CAD6:

		if (constant46 != 0)
            goto INSN_18141CB33
        endif

		if (local4 != 0)
		    System.Int32 -1 = 4294967295

		    if ( == 315)

		        INSN_18141CAF7:
		        throw new System.NullReferenceException()

		        INSN_18141CB0A:
		        throw new System.NullReferenceException()

		        INSN_18141CB10:

		        INSN_18141CB33:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	static System.Boolean IsOverriddenClip(ProjectM.Hybrid.HybridModelAnimationComponent animationComponent, System.String animationName, ProjectM.Hybrid.SetHybridModelAnimationSystem/ClipData& overriddenClipData)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.AnimationCollection animationCollection = animationComponent.AnimationCollection

		System.Boolean boolean = UnityEngine.Object.op_Implicit(animationCollection) //(Object exists)

		if (boolean != False)
		    UnityEngine.Animator animator = animationComponent.Animator

		    UnityEngine.RuntimeAnimatorController runtimeAnimatorController = animator.runtimeAnimatorController
		    ProjectM.AnimationCollection animationCollection2 = animationComponent.AnimationCollection
		    System.Collections.Generic.List`1<ProjectM.AnimationCollection/ControllerSettingsCollection> locomotionSettings = animationCollection2.LocomotionSettings

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		          = local3.

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(animationCollection, runtimeAnimatorController) //(Object x, Object y)

		        if (boolean3 != False)
		              = local3.

		            if (runtimeAnimatorController != 0)

		                if ( != 0)

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		                    T current = enumerator2.current

		                    System.Boolean boolean4 = .MoveNext()

		                    if (boolean4 == False)
                                goto INSN_18141C266
                            endif

		                    [instruction error - managed method being called is null]

		                    if (boolean4 == False)
                                goto INSN_18141C200
                            endif
		                    overriddenClipData.EndStance = local4
		                    overriddenClipData.Clip = 0
		                    local4 += 1

		                    INSN_18141C266:
		                    local4 += 1

		                    .Dispose()

		                    if (current != 0)
                                goto INSN_18141C377
                            endif

		                    if (local4 == 0)
                                goto INSN_18141C2CD
                            endif
		                    System.Int32 -1 = 4294967295

		                    if (constant47 != 230)
                                goto INSN_18141C2C0
                            endif

		                    INSN_18141C2C0:

		                    INSN_18141C2CD:
		                    ulong local27 = 0
		                    local26 += 1
		                else
		                    local4 += 1
		                endif
                        

		                .Dispose()

		                if (constant54 != 0)
                            goto INSN_18141C387
                        endif

		                if (local4 == 0)
                            goto INSN_18141C366
                        endif
		                System.Int32 -1 = 4294967295

		                if ( != 230)
                            goto INSN_18141C366
                        endif
		                return local3
		            endif
                    
		            ulong local30 = 0
		            overriddenClipData.Clip = local30
		            overriddenClipData.EndStance = local30
		            throw new System.NullReferenceException()

		            INSN_18141C377:
		            throw new System.NullReferenceException()

		            INSN_18141C387:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	static System.Void TryRemapToRandomClip(ProjectM.Hybrid.HybridModelAnimationComponent animationComponent, System.String& animationName, UnityEngine.AnimationClip& clip)
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.AnimationCollection animationCollection = animationComponent.AnimationCollection
		ProjectM.AnimationCollection/RandomizedAnimationArray randomizedAnimationClips = animationCollection.RandomizedAnimationClips

		System.Int32 length = randomizedAnimationClips.Length

		if (local4 < length)
		    ProjectM.AnimationCollection animationCollection2 = animationComponent.AnimationCollection
		    ProjectM.AnimationCollection/RandomizedAnimationArray randomizedAnimationClips2 = animationCollection2.RandomizedAnimationClips

		    T item = .Item
		    ulong local11 = 0

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18141CC4D
            endif
		    local11 += 1
		endwhile
        
		goto INSN_18141CCC7
        
		local3 += 1

		INSN_18141CC4D:
		ulong local15 = 0

		[instruction error - managed method being called is null]
		animationName. = constant17
		clip. = constant17
		endif
    

		INSN_18141CCC7:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelAnimationComponent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.AnimatorPlayAnimationBuffer>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local11 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local11, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelAnimationComponent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.AnimatorPlayAnimationBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


