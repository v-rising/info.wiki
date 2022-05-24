Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelAnimationComponent animationComponent, Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimatorPlayAnimationBuffer> playAnimationBuffer)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		System.Int32 length = playAnimationBuffer.Length

		if (local5 < length)

		    T item = .Item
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
		      = .
		      = .
		      = .
		      = .
		      = .

		    if ( != 0)
		        UnityEngine.Animator animator = animationComponent.Animator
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
		          = .
		          = .
		          = .
		          = .
		          = .

		        animator.CrossFadeInFixedTime()

		        if (constant39 != 0)
		            UnityEngine.Animator animator2 = animationComponent.Animator

		            System.Single speed = animator2.speed

		            System.String string = System.String.Format()

		            UnityEngine.Debug.Log(string) //(Object message)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent> animationListeners = animationComponent.AnimationListeners

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_1821B274E
                endif

		        local4.Play()

		        INSN_1821B274E:
		        local5 += 1

		        .Dispose()

		        if (constant69 != 0)
                    goto INSN_1821B2D51
                endif

		        if (local5 == 0)
                    goto INSN_1821B27D5
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 710)
                    goto INSN_1821B27D5
                endif
		        local5 += 1
		    endif
            

		    System.String string2 = .ToString()

		    System.Boolean boolean2 = ProjectM.Hybrid.SetHybridModelAnimationSystem.TryFindClip(animationComponent, string2, local4) //(HybridModelAnimationComponent animationComponent, String animationName, ClipData& clipData)

		    if (boolean2 != False)
                goto INSN_1821B281B
            endif

		    ProjectM.Hybrid.SetHybridModelAnimationSystem.TryRemapToRandomClip(animationComponent, string2, local4) //(HybridModelAnimationComponent animationComponent, String& animationName, AnimationClip& clip)

		    INSN_1821B281B:
		    ulong local32 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(local4, local32) //(Object x, Object y)

		    if (boolean3 != False)
                goto INSN_1821B2CC1
            endif

		    if (constant89 > local6)
                goto INSN_1821B289C
            endif
		    UnityEngine.Animator animator3 = animationComponent.Animator

		    animator3.Play()

		    INSN_1821B289C:
		    UnityEngine.Animator animator4 = animationComponent.Animator

		    animator4.CrossFadeInFixedTime()

		    Unity.Assertions.Assert.IsTrue()

		    System.Single length2 = local4.length

		    if ( != 1)
                goto INSN_1821B293B
            endif

		    INSN_1821B293B:
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent> animationListeners2 = animationComponent.AnimationListeners

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1821B29CA
            endif

		    local4.Play()

		    INSN_1821B29CA:
		    local5 += 1

		    .Dispose()

		    if (constant115 != 0)
                goto INSN_1821B2D80
            endif

		    if (local5 == 0)
                goto INSN_1821B2A39
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1821B2A39:

		    if (constant122 != 1)
                goto INSN_1821B2AF7
            endif

		    if ( != 0)
                goto INSN_1821B2A71
            endif

		    INSN_1821B2A71:

		    System.String string3 = System.String.Concat("float_speed_auto_", string2) //(String str0, String str1)

		    [instruction error - managed method being called is null]
		    System.Object[] local55 = new System.Object[5]

		    INSN_1821B2AF7:

		    if (local55 == 2)
		    endwhile
            
		    goto INSN_1821B2DF3
            
		    local55[0] = string2
		    local55[1] = constant139
		    local55[2] = constant139
		    local55[3] = constant139
		    local55[4] = constant139

		    System.String string4 = System.String.Format("Play {0} layer: {1} normalized time: {2} blend: {3} Speed: {4}", local55) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string4) //(Object message)
		    local5 += 1

		    INSN_1821B2CC1:

		    System.String string5 = System.String.Concat("Tried to play animation ", string2, " but no clip were found!") //(String str0, String str1, String str2)

		    UnityEngine.Debug.Log(string5) //(Object message)
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1821B2D51:

		INSN_1821B2D80:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.SetHybridModelAnimationSystem/<>c__DisplayClass0_0& displayClass)
		this.logNewAnimations = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Hybrid.SetHybridModelAnimationSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.logNewAnimations = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Hybrid.AnimatorPlayAnimationBuffer> runtime_playAnimationBuffer = runtimes.runtime_playAnimationBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelAnimationComponent hybridModelAnimationComponent = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.SetHybridModelAnimationSystem componentSystem, ProjectM.Hybrid.SetHybridModelAnimationSystem/<>c__DisplayClass0_0& displayClass)
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		ulong local4 = 0

		.ScheduleTimeInitialize(componentSystem, local4) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.SetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


