Type: SequenceNodeOverrideData


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Boolean GetOverrideDataIfExists(System.String nodeGUID, System.Boolean& overiddenDuration)
		ProjectM.Sequencer.SequenceNodeOverrideData/<>c__DisplayClass12_0 enumeratorInstance = new ProjectM.Sequencer.SequenceNodeOverrideData/<>c__DisplayClass12_0()

		enumeratorInstance..ctor()
		enumeratorInstance.nodeGUID = nodeGUID
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides
		System.Predicate`1<ProjectM.Sequencer.ParticleNodeOverride> predicate = new System.Predicate`1<ProjectM.Sequencer.ParticleNodeOverride>()

		predicate..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Sequencer.ParticleNodeOverride particleNodeOverride = particleNodeOverrides.Find(predicate) //(Predicate`1 match)

		if (particleNodeOverride == 0)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.ScreenShakeNodeOverride> screenShakeNodeOverrides = this.ScreenShakeNodeOverrides
		    System.Predicate`1<ProjectM.Sequencer.ScreenShakeNodeOverride> predicate2 = new System.Predicate`1<ProjectM.Sequencer.ScreenShakeNodeOverride>()

		    predicate2..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.Sequencer.ScreenShakeNodeOverride screenShakeNodeOverride = screenShakeNodeOverrides.Find(predicate2) //(Predicate`1 match)

		    if (screenShakeNodeOverride == 0)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeNodeOverride> materialChangeNodeOverrides = this.MaterialChangeNodeOverrides
		        System.Predicate`1<ProjectM.Sequencer.MaterialChangeNodeOverride> predicate3 = new System.Predicate`1<ProjectM.Sequencer.MaterialChangeNodeOverride>()

		        predicate3..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        ProjectM.Sequencer.MaterialChangeNodeOverride materialChangeNodeOverride = materialChangeNodeOverrides.Find(predicate3) //(Predicate`1 match)

		        if (materialChangeNodeOverride == 0)
		            System.Collections.Generic.List`1<ProjectM.Sequencer.SoundNodeOverride> soundNodeOverrides = this.SoundNodeOverrides
		            System.Predicate`1<ProjectM.Sequencer.SoundNodeOverride> predicate4 = new System.Predicate`1<ProjectM.Sequencer.SoundNodeOverride>()

		            predicate4..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            ProjectM.Sequencer.SoundNodeOverride soundNodeOverride = soundNodeOverrides.Find(predicate4) //(Predicate`1 match)

		            if (soundNodeOverride == 0)
		                System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides
		                System.Predicate`1<ProjectM.Sequencer.AnimationNodeOverride> predicate5 = new System.Predicate`1<ProjectM.Sequencer.AnimationNodeOverride>()

		                predicate5..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                ProjectM.Sequencer.AnimationNodeOverride animationNodeOverride = animationNodeOverrides.Find(predicate5) //(Predicate`1 match)

		                if (animationNodeOverride == 0)
		                    System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride> animatorParameterNodeOverrides = this.AnimatorParameterNodeOverrides
		                    System.Predicate`1<ProjectM.Sequencer.AnimatorParameterNodeOverride> predicate6 = new System.Predicate`1<ProjectM.Sequencer.AnimatorParameterNodeOverride>()

		                    predicate6..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                    ProjectM.Sequencer.AnimatorParameterNodeOverride animatorParameterNodeOverride = animatorParameterNodeOverrides.Find(predicate6) //(Predicate`1 match)

		                    if (animatorParameterNodeOverride == 0)
		                        System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectNodeOverride> fullscreenEffectNodeOverrides = this.FullscreenEffectNodeOverrides
		                        System.Predicate`1<ProjectM.Sequencer.FullscreenEffectNodeOverride> predicate7 = new System.Predicate`1<ProjectM.Sequencer.FullscreenEffectNodeOverride>()

		                        predicate7..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                        ProjectM.Sequencer.FullscreenEffectNodeOverride fullscreenEffectNodeOverride = fullscreenEffectNodeOverrides.Find(predicate7) //(Predicate`1 match)

		                        if (fullscreenEffectNodeOverride == 0)
		                            System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride> voiceNodeOverrides = this.VoiceNodeOverrides
		                            System.Predicate`1<ProjectM.Sequencer.VoiceNodeOverride> predicate8 = new System.Predicate`1<ProjectM.Sequencer.VoiceNodeOverride>()

		                            predicate8..ctor(enumeratorInstance, {'<GetOverrideDataIfExists>b__7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		                            ProjectM.Sequencer.VoiceNodeOverride voiceNodeOverride = voiceNodeOverrides.Find(predicate8) //(Predicate`1 match)
		                            ulong local29 = 0
		                            return local29
		                        endif
                                
		                        System.Boolean useDuration_Override = particleNodeOverride.UseDuration_Override
		                        overiddenDuration.m_value = useDuration_Override
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.ParticleNodeOverride GetParticleOverrides(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CD1EED
            endif

		    if (local3 == 0)
                goto INSN_184CD1ED2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CD1ED2
            endif
		    return local3

		    INSN_184CD1ED2:
		    ulong local13 = 0

		    ProjectM.Sequencer.ParticleNodeOverride particleNodeOverride = ProjectM.Sequencer.ParticleNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD1EED:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	UnityEngine.GameObject GetParticlePrefab(System.String nodeGuid, UnityEngine.GameObject originalPrefab, System.Boolean& useOverride)
		ulong local5 = 0
		ulong local6 = 0
		useOverride.m_value = local5
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local5.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local5.ValidateVersion()
		          = local5.
		        useOverride.m_value = boolean2

		        if ( == 0)
                    goto INSN_184CD204E
                endif
		          = local5.

		        UnityEngine.GameObject gameObject = local5.gameObject
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_184CD20E3
            endif

		    if (local6 == 0)
                goto INSN_184CD20B9
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 103)
                goto INSN_184CD20B9
            endif
		    return local6

		    INSN_184CD20B9:
		    return constant19
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD20E3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> GetVisualEffectParameters(System.String particleNodeGUID)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD2789
                endif

		        System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectData = local2.GetVisualEffectData()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_184CD2827
            endif

		    if (local3 == 0)
                goto INSN_184CD27F2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 91)
                goto INSN_184CD27F2
            endif
		    return local3

		    INSN_184CD27F2:
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>()

		    list..ctor()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD2827:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.ScreenShakeNodeOverride GetScreenShake(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.ScreenShakeNodeOverride> screenShakeNodeOverrides = this.ScreenShakeNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CD229D
            endif

		    if (local3 == 0)
                goto INSN_184CD2282
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CD2282
            endif
		    return local3

		    INSN_184CD2282:
		    ulong local13 = 0

		    ProjectM.Sequencer.ScreenShakeNodeOverride screenShakeNodeOverride = ProjectM.Sequencer.ScreenShakeNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD229D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	Stunlock.Fmod.FmodEvent GetSoundEvent(System.String nodeGuid, Stunlock.Fmod.FmodEvent originalFmodEvent)
		ulong local4 = 0
		ulong local5 = 0
		  = nodeGuid.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local4.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD23DF
                endif
		          = local4.
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_184CD246B
            endif

		    if (local5 == 0)
                goto INSN_184CD2453
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 87)
                goto INSN_184CD2453
            endif
		    return constant19

		    INSN_184CD2453:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD246B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.String GetAnimationName(System.String nodeGuid, System.String animationName)
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local4.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CCE854
                endif
		          = local4.
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant19 != 0)
                goto INSN_184CCE8DB
            endif

		    if (local5 == 0)
                goto INSN_184CCE8C4
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 87)
                goto INSN_184CCE8C4
            endif
		    return local5

		    INSN_184CCE8C4:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CCE8DB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<ProjectM.AnimationTypeEnum> GetOverridenAnimationType(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD1ABC
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD1B40
            endif

		    if (local3 == 0)
                goto INSN_184CD1B29
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD1B29
            endif
		    return local3

		    INSN_184CD1B29:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD1B40:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<System.Single> GetOverridenAnimationBlendInTime(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD0F4E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD0FD2
            endif

		    if (local3 == 0)
                goto INSN_184CD0FBB
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD0FBB
            endif
		    return local3

		    INSN_184CD0FBB:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD0FD2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<System.Single> GetOverridenAnimationBlendOutTime(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD132E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD13B2
            endif

		    if (local3 == 0)
                goto INSN_184CD139B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD139B
            endif
		    return local3

		    INSN_184CD139B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD13B2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<System.Single> GetOverridenAnimationBlendOutIfRunningTime(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD113E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD11C2
            endif

		    if (local3 == 0)
                goto INSN_184CD11AB
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD11AB
            endif
		    return local3

		    INSN_184CD11AB:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD11C2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<System.Boolean> GetOverridenAnimationExitIfRunning(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD170E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD1792
            endif

		    if (local3 == 0)
                goto INSN_184CD177B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD177B
            endif
		    return local3

		    INSN_184CD177B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD1792:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationLayerData_Override> GetOverridenAnimationLayers(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD18D0
                endif
		          = local2.
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_184CD194F
            endif

		    if (local3 == 0)
                goto INSN_184CD1939
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 87)
                goto INSN_184CD1939
            endif
		    return local3

		    INSN_184CD1939:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD194F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<System.Single> GetOverridenAnimationDuration(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD151E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD15A2
            endif

		    if (local3 == 0)
                goto INSN_184CD158B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD158B
            endif
		    return local3

		    INSN_184CD158B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD15A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Nullable`1<System.Boolean> GetOverridenChestAimIk(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        ulong local9 = 0

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD1CAE
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_184CD1D32
            endif

		    if (local3 == 0)
                goto INSN_184CD1D1B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_184CD1D1B
            endif
		    return local3

		    INSN_184CD1D1B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD1D32:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.String GetOverriddenAnimatorParameterName(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride> animatorParameterNodeOverrides = this.AnimatorParameterNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()

		        if ( == 0)
                    goto INSN_184CD08C4
                endif
		          = local2.
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant19 != 0)
                goto INSN_184CD0952
            endif

		    if (local3 == 0)
                goto INSN_184CD092D
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 91)
                goto INSN_184CD092D
            endif
		    return local3

		    INSN_184CD092D:
		    System.String empty = System.String.Empty
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD0952:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.SoundNodeOverride GetSoundNodeOverride(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.SoundNodeOverride> soundNodeOverrides = this.SoundNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CD262D
            endif

		    if (local3 == 0)
                goto INSN_184CD2612
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CD2612
            endif
		    return local3

		    INSN_184CD2612:
		    ulong local13 = 0

		    ProjectM.Sequencer.SoundNodeOverride soundNodeOverride = ProjectM.Sequencer.SoundNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD262D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.AnimationNodeOverride GetAnimationOverride(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CCEA9D
            endif

		    if (local3 == 0)
                goto INSN_184CCEA82
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CCEA82
            endif
		    return local3

		    INSN_184CCEA82:
		    ulong local13 = 0

		    ProjectM.Sequencer.AnimationNodeOverride animationNodeOverride = ProjectM.Sequencer.AnimationNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CCEA9D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.AnimatorParameterNodeOverride GetAnimatorParameterOverride(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride> animatorParameterNodeOverrides = this.AnimatorParameterNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CCEC5D
            endif

		    if (local3 == 0)
                goto INSN_184CCEC42
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CCEC42
            endif
		    return local3

		    INSN_184CCEC42:
		    ulong local13 = 0

		    ProjectM.Sequencer.AnimatorParameterNodeOverride animatorParameterNodeOverride = ProjectM.Sequencer.AnimatorParameterNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CCEC5D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.MaterialChangeNodeOverride GetMaterialChangeOverride(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeNodeOverride> materialChangeNodeOverrides = this.MaterialChangeNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CD077D
            endif

		    if (local3 == 0)
                goto INSN_184CD0762
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CD0762
            endif
		    return local3

		    INSN_184CD0762:
		    ulong local13 = 0

		    ProjectM.Sequencer.MaterialChangeNodeOverride materialChangeNodeOverride = ProjectM.Sequencer.MaterialChangeNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD077D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.FullscreenEffectNodeOverride GetFullscreenEffect(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectNodeOverride> fullscreenEffectNodeOverrides = this.FullscreenEffectNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CCFB4D
            endif

		    if (local3 == 0)
                goto INSN_184CCFB32
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CCFB32
            endif
		    return local3

		    INSN_184CCFB32:
		    ulong local13 = 0

		    ProjectM.Sequencer.FullscreenEffectNodeOverride fullscreenEffectNodeOverride = ProjectM.Sequencer.FullscreenEffectNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CCFB4D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.VoiceOverType GetVoiceType(System.String nodeGuid, ProjectM.VoiceOverType originalVoiceType)
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride> voiceNodeOverrides = this.VoiceNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local4.ValidateVersion()

		        if ( != 0)
                    goto INSN_184CD2B3F
                endif
		        local5 += 1

		        INSN_184CD2B3F:
		          = local5.
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant19 != 0)
                goto INSN_184CD2BDE
            endif

		    if (local5 == 0)
                goto INSN_184CD2BC7
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 91)
                goto INSN_184CD2BC7
            endif
		    return local5

		    INSN_184CD2BC7:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD2BDE:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	ProjectM.Sequencer.VoiceNodeOverride GetVoiceNodeOverride(System.String nodeGuid)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride> voiceNodeOverrides = this.VoiceNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        System.Boolean boolean2 = local2.ValidateVersion()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_184CD29ED
            endif

		    if (local3 == 0)
                goto INSN_184CD29D2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_184CD29D2
            endif
		    return local3

		    INSN_184CD29D2:
		    ulong local13 = 0

		    ProjectM.Sequencer.VoiceNodeOverride voiceNodeOverride = ProjectM.Sequencer.VoiceNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184CD29ED:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)
		ulong local3 = 0
		ulong local4 = 0

		if (this.PlayInFlyMode != local4)
		    System.Int64 local6 =  * 0xFFB1CB1F
		endif
        
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184CCF015
        endif

		if ( == 0)
            goto INSN_184CCEFC4
        endif

		System.Boolean boolean2 = local3.System.IConvertible.ToBoolean()
		System.Int64 local12 =  * 0x5AAAAAD7
		boolean2 -= local12

		INSN_184CCF015:
		local4 += 1

		.Dispose()

		if (constant54 != 0)
            goto INSN_184CCF8E1
        endif

		if (local4 == 0)
            goto INSN_184CCF084
        endif
		System.Int32 -1 = 4294967295

		INSN_184CCF084:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184CCF114
        endif

		if ( == 0)
            goto INSN_184CCF0C0
        endif

		System.Boolean boolean4 = local3.System.IConvertible.ToBoolean()
		System.Int64 local19 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean4
		boolean2 -= local19

		INSN_184CCF114:
		local14 += 1

		.Dispose()

		if (constant75 != 0)
            goto INSN_184CCF8F2
        endif

		if (local14 == 0)
            goto INSN_184CCF186
        endif
		System.Int32 local21 = local14 - 1

		INSN_184CCF186:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_184CCF217
        endif

		if ( == 0)
            goto INSN_184CCF1C0
        endif

		System.Boolean boolean6 = local3.System.IConvertible.ToBoolean()
		System.Int64 local26 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean6
		boolean2 -= local26

		INSN_184CCF217:
		local21 += 1

		.Dispose()

		if (constant95 != 0)
            goto INSN_184CCF903
        endif

		if (local21 == 0)
            goto INSN_184CCF28C
        endif
		System.Int32 local28 = local21 - 1
		local21 = local28
		if ( == 252) local21 = local28

		INSN_184CCF28C:

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_184CCF327
        endif

		if ( == 0)
            goto INSN_184CCF2D0
        endif

		System.Boolean boolean8 = local3.System.IConvertible.ToBoolean()
		System.Int64 local33 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean8
		boolean2 -= local33

		INSN_184CCF327:
		local21 += 1

		.Dispose()

		if (constant115 != 0)
            goto INSN_184CCF914
        endif

		if (local21 == 0)
            goto INSN_184CCF39C
        endif
		System.Int32 local35 = local21 - 1
		local21 = local35
		if ( == 327) local21 = local35

		INSN_184CCF39C:

		System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean9 = .MoveNext()

		if (boolean9 == False)
            goto INSN_184CCF437
        endif

		if ( == 0)
            goto INSN_184CCF3E0
        endif

		System.Boolean boolean10 = local3.System.IConvertible.ToBoolean()
		System.Int64 local40 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean10
		boolean2 -= local40

		INSN_184CCF437:
		local21 += 1

		.Dispose()

		if (constant135 != 0)
            goto INSN_184CCF925
        endif

		if (local21 == 0)
            goto INSN_184CCF4AC
        endif
		System.Int32 local42 = local21 - 1
		local21 = local42
		if ( == 402) local21 = local42

		INSN_184CCF4AC:

		System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		System.Boolean boolean11 = .MoveNext()

		if (boolean11 == False)
            goto INSN_184CCF547
        endif

		if ( == 0)
            goto INSN_184CCF4F0
        endif

		System.Boolean boolean12 = local3.System.IConvertible.ToBoolean()
		System.Int64 local47 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean12
		boolean2 -= local47

		INSN_184CCF547:
		local21 += 1

		.Dispose()

		if (constant155 != 0)
            goto INSN_184CCF936
        endif

		if (local21 == 0)
            goto INSN_184CCF5BC
        endif
		System.Int32 local49 = local21 - 1
		local21 = local49
		if ( == 477) local21 = local49

		INSN_184CCF5BC:

		System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		System.Boolean boolean13 = .MoveNext()

		if (boolean13 == False)
            goto INSN_184CCF657
        endif

		if ( == 0)
            goto INSN_184CCF600
        endif

		System.Boolean boolean14 = local3.System.IConvertible.ToBoolean()
		System.Int64 local54 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean14
		boolean2 -= local54

		INSN_184CCF657:
		local21 += 1

		.Dispose()

		if (constant175 != 0)
            goto INSN_184CCF947
        endif

		if (local21 == 0)
            goto INSN_184CCF6CC
        endif
		System.Int32 local56 = local21 - 1
		local21 = local56
		if ( == 552) local21 = local56

		INSN_184CCF6CC:

		System.Collections.Generic.List`1/Enumerator<T> enumerator8 = .GetEnumerator()

		System.Boolean boolean15 = .MoveNext()

		if (boolean15 == False)
            goto INSN_184CCF767
        endif

		if ( == 0)
            goto INSN_184CCF710
        endif

		System.Boolean boolean16 = local3.System.IConvertible.ToBoolean()
		System.Int64 local61 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean16
		boolean2 -= local61

		INSN_184CCF767:
		local21 += 1

		.Dispose()

		if (constant195 != 0)
            goto INSN_184CCF958
        endif

		if (local21 == 0)
            goto INSN_184CCF7D7
        endif
		System.Int32 local63 = local21 - 1
		local21 = local63
		if ( == 627) local21 = local63

		INSN_184CCF7D7:

		System.Collections.Generic.List`1/Enumerator<T> enumerator9 = .GetEnumerator()
		T current = enumerator9.current
		  = enumerator9.

		System.Boolean boolean17 = .MoveNext()

		if (boolean17 == False)
            goto INSN_184CCF88E
        endif

		if (boolean17 == False)
            goto INSN_184CCF820
        endif

		System.Int32 deterministicHash = .GetDeterministicHash()
		System.Int64 local71 = boolean2 * 0x5AAAAAD7
		deterministicHash -= local71

		INSN_184CCF88E:

		.Dispose()

		if (constant211 != 0)
            goto INSN_184CCF963
        endif
		local21 = deterministicHash
		return local21
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184CCF8E1:
		throw new System.NullReferenceException()

		INSN_184CCF8F2:
		throw new System.NullReferenceException()

		INSN_184CCF903:
		throw new System.NullReferenceException()

		INSN_184CCF914:
		throw new System.NullReferenceException()

		INSN_184CCF925:
		throw new System.NullReferenceException()

		INSN_184CCF936:
		throw new System.NullReferenceException()

		INSN_184CCF947:
		throw new System.NullReferenceException()

		INSN_184CCF958:

		INSN_184CCF963:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	UnityEngine.GameObject[] GetGameObjectReferences()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.TypeCode typeCode = local1.GetTypeCode()
		endif
        
		local2 += 1

		.Dispose()

		if (constant51 != 0)
            goto INSN_184CD0510
        endif

		if (local2 == 0)
            goto INSN_184CCFEEB
        endif
		System.Int32 -1 = 4294967295

		INSN_184CCFEEB:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_184CCFF58
        endif

		System.TypeCode typeCode2 = local1.GetTypeCode()

		INSN_184CCFF58:
		local10 += 1

		.Dispose()

		if (constant69 != 0)
            goto INSN_184CD0521
        endif

		if (local10 == 0)
            goto INSN_184CCFFBB
        endif
		System.Int32 local16 = local10 - 1

		INSN_184CCFFBB:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184CD002D
        endif

		System.TypeCode typeCode3 = local1.GetTypeCode()

		INSN_184CD002D:
		local16 += 1

		.Dispose()

		if (constant86 != 0)
            goto INSN_184CD0532
        endif

		if (local16 == 0)
            goto INSN_184CD0093
        endif
		System.Int32 local22 = local16 - 1
		local16 = local22
		if ( == 162) local16 = local22

		INSN_184CD0093:

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_184CD010E
        endif

		System.TypeCode typeCode4 = local1.GetTypeCode()

		INSN_184CD010E:
		local16 += 1

		.Dispose()

		if (constant103 != 0)
            goto INSN_184CD0543
        endif

		if (local16 == 0)
            goto INSN_184CD0177
        endif
		System.Int32 local28 = local16 - 1
		local16 = local28
		if ( == 215) local16 = local28

		INSN_184CD0177:

		System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_184CD01EF
        endif

		System.TypeCode typeCode5 = local1.GetTypeCode()

		INSN_184CD01EF:
		local16 += 1

		.Dispose()

		if (constant120 != 0)
            goto INSN_184CD0554
        endif

		if (local16 == 0)
            goto INSN_184CD0258
        endif
		System.Int32 local34 = local16 - 1
		local16 = local34
		if ( == 268) local16 = local34

		INSN_184CD0258:

		System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		System.Boolean boolean6 = .MoveNext()

		if (boolean6 == False)
            goto INSN_184CD02DE
        endif

		System.TypeCode typeCode6 = local1.GetTypeCode()

		INSN_184CD02DE:
		local16 += 1

		.Dispose()

		if (constant137 != 0)
            goto INSN_184CD0565
        endif

		if (local16 == 0)
            goto INSN_184CD0347
        endif
		System.Int32 local40 = local16 - 1
		local16 = local40
		if ( == 321) local16 = local40

		INSN_184CD0347:

		System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_184CD03BF
        endif

		System.TypeCode typeCode7 = local1.GetTypeCode()

		INSN_184CD03BF:
		local16 += 1

		.Dispose()

		if (constant154 != 0)
            goto INSN_184CD0576
        endif

		if (local16 == 0)
            goto INSN_184CD0424
        endif
		System.Int32 local46 = local16 - 1
		local16 = local46
		if ( == 374) local16 = local46

		INSN_184CD0424:

		System.Collections.Generic.List`1/Enumerator<T> enumerator8 = .GetEnumerator()

		System.Boolean boolean8 = .MoveNext()

		if (boolean8 == False)
            goto INSN_184CD049E
        endif

		System.TypeCode typeCode8 = local1.GetTypeCode()

		INSN_184CD049E:

		.Dispose()

		if (constant170 != 0)
            goto INSN_184CD0587
        endif

		UnityEngine.GameObject[] gameObjectArray = list.ToArray()
		return gameObjectArray
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184CD0510:
		throw new System.NullReferenceException()

		INSN_184CD0521:
		throw new System.NullReferenceException()

		INSN_184CD0532:
		throw new System.NullReferenceException()

		INSN_184CD0543:
		throw new System.NullReferenceException()

		INSN_184CD0554:
		throw new System.NullReferenceException()

		INSN_184CD0565:
		throw new System.NullReferenceException()

		INSN_184CD0576:
		throw new System.NullReferenceException()

		INSN_184CD0587:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Boolean HasOverrides(ProjectM.Sequencer.SequenceEditorObject sequence)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides = this.ParticleNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.ScreenShakeNodeOverride> screenShakeNodeOverrides = this.ScreenShakeNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeNodeOverride> materialChangeNodeOverrides = this.MaterialChangeNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.SoundNodeOverride> soundNodeOverrides = this.SoundNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> animationNodeOverrides = this.AnimationNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride> animatorParameterNodeOverrides = this.AnimatorParameterNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectNodeOverride> fullscreenEffectNodeOverrides = this.FullscreenEffectNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride> voiceNodeOverrides = this.VoiceNodeOverrides
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameterMapper> blackboardParameters = this.BlackboardParameters

		if ( > local4)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode>()

		    list..ctor()

		    .InternalGetExposedNodes()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> particleNodeOverrides2 = this.ParticleNodeOverrides

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local3.

		        System.Boolean boolean2 = this.NodeExistsInExposedNodes()

		        if (boolean2 != False)

		            if ( == 0)

		                if ( == 0)

		                    if ( != 0)
		                        local4 += 1
		                    else
		                        local4 += 1
		                    else
		                        local4 += 1
		                    else
		                        local4 += 1
		                    endif
                            

		                    .Dispose()

		                    if (constant76 != 0)
                                goto INSN_184CD40A5
                            endif

		                    if (local4 == 0)
                                goto INSN_184CD3207
                            endif
		                    System.Int32 -1 = 4294967295

		                    if (constant78 == 0x530)
                                goto INSN_184CD403A
                            endif

		                    INSN_184CD3207:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                    System.Boolean boolean3 = .MoveNext()

		                    if (boolean3 == False)
                                goto INSN_184CD336C
                            endif
		                      = local3.

		                    System.Boolean boolean4 = .NodeExistsInExposedNodes()

		                    if (boolean4 == False)
                                goto INSN_184CD3241
                            endif

		                    if ( != 0)
                                goto INSN_184CD3347
                            endif

		                    if ( != 0)
                                goto INSN_184CD3322
                            endif

		                    if ( != 0)
                                goto INSN_184CD32FA
                            endif

		                    if ( != 0)
                                goto INSN_184CD32D2
                            endif

		                    if ( == 0)
                                goto INSN_184CD3241
                            endif
		                    local30 += 1

		                    INSN_184CD32D2:
		                    local30 += 1

		                    INSN_184CD32FA:
		                    local30 += 1

		                    INSN_184CD3322:
		                    local30 += 1

		                    INSN_184CD3347:
		                    local30 += 1

		                    INSN_184CD336C:
		                    local30 += 1

		                    .Dispose()

		                    if (constant99 != 0)
                                goto INSN_184CD40B6
                            endif

		                    if (local30 == 0)
                                goto INSN_184CD33EC
                            endif
		                    System.Int32 local48 = local30 - 1

		                    if (constant101 == 0x530)
                                goto INSN_184CD403A
                            endif

		                    INSN_184CD33EC:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                    System.Boolean boolean5 = .MoveNext()

		                    if (boolean5 == False)
                                goto INSN_184CD35BF
                            endif
		                      = local3.

		                    System.Boolean boolean6 = .NodeExistsInExposedNodes()

		                    if (boolean6 == False)
                                goto INSN_184CD3430
                            endif

		                    if ( != 0)
                                goto INSN_184CD359A
                            endif

		                    if ( != 0)
                                goto INSN_184CD3575
                            endif

		                    if ( != 0)
                                goto INSN_184CD354D
                            endif

		                    if ( != 0)
                                goto INSN_184CD3525
                            endif

		                    if ( != 0)
                                goto INSN_184CD34FD
                            endif

		                    if ( != 0)
                                goto INSN_184CD34D5
                            endif

		                    if ( == 0)
                                goto INSN_184CD3430
                            endif
		                    local48 += 1

		                    INSN_184CD34D5:
		                    local48 += 1

		                    INSN_184CD34FD:
		                    local48 += 1

		                    INSN_184CD3525:
		                    local48 += 1

		                    INSN_184CD354D:
		                    local48 += 1

		                    INSN_184CD3575:
		                    local48 += 1

		                    INSN_184CD359A:
		                    local48 += 1

		                    INSN_184CD35BF:
		                    local48 += 1

		                    .Dispose()

		                    if (constant123 != 0)
                                goto INSN_184CD40C7
                            endif

		                    if (local48 == 0)
                                goto INSN_184CD363F
                            endif
		                    System.Int32 local70 = local48 - 1
		                    local48 = local70

		                    if (constant125 == 0x530)
                                goto INSN_184CD403A
                            endif
		                    if (constant125 == 586) local48 = local70

		                    INSN_184CD363F:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		                    System.Boolean boolean7 = .MoveNext()

		                    if (boolean7 == False)
                                goto INSN_184CD37AB
                            endif
		                      = local3.

		                    System.Boolean boolean8 = .NodeExistsInExposedNodes()

		                    if (boolean8 == False)
                                goto INSN_184CD3680
                            endif

		                    if ( != 0)
                                goto INSN_184CD3786
                            endif

		                    if ( != 0)
                                goto INSN_184CD3761
                            endif

		                    if ( != 0)
                                goto INSN_184CD3739
                            endif

		                    if ( != 0)
                                goto INSN_184CD3711
                            endif

		                    if ( == 0)
                                goto INSN_184CD3680
                            endif
		                    local48 += 1

		                    INSN_184CD3711:
		                    local48 += 1

		                    INSN_184CD3739:
		                    local48 += 1

		                    INSN_184CD3761:
		                    local48 += 1

		                    INSN_184CD3786:
		                    local48 += 1

		                    INSN_184CD37AB:
		                    local48 += 1

		                    .Dispose()

		                    if (constant145 != 0)
                                goto INSN_184CD40D8
                            endif

		                    if (local48 == 0)
                                goto INSN_184CD382B
                            endif
		                    System.Int32 local88 = local48 - 1
		                    local48 = local88

		                    if (constant147 == 0x530)
                                goto INSN_184CD403A
                            endif
		                    if (constant147 == 736) local48 = local88

		                    INSN_184CD382B:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		                    System.Boolean boolean9 = .MoveNext()

		                    if (boolean9 == False)
                                goto INSN_184CD3937
                            endif
		                      = local3.

		                    System.Boolean boolean10 = .NodeExistsInExposedNodes()

		                    if (boolean10 == False)
                                goto INSN_184CD3870
                            endif

		                    if ( != 0)
                                goto INSN_184CD3912
                            endif

		                    if ( != 0)
                                goto INSN_184CD38ED
                            endif

		                    if ( == 0)
                                goto INSN_184CD3870
                            endif
		                    local48 += 1

		                    INSN_184CD38ED:
		                    local48 += 1

		                    INSN_184CD3912:
		                    local48 += 1

		                    INSN_184CD3937:
		                    local48 += 1

		                    .Dispose()

		                    if (constant165 != 0)
                                goto INSN_184CD40E9
                            endif

		                    if (local48 == 0)
                                goto INSN_184CD39B7
                            endif
		                    System.Int32 local102 = local48 - 1
		                    local48 = local102

		                    if (constant167 == 0x530)
                                goto INSN_184CD403A
                            endif
		                    if (constant167 == 852) local48 = local102

		                    INSN_184CD39B7:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		                    System.Boolean boolean11 = .MoveNext()

		                    if (boolean11 == False)
                                goto INSN_184CD3AEA
                            endif
		                      = local3.

		                    System.Boolean boolean12 = .NodeExistsInExposedNodes()

		                    if (boolean12 == False)
                                goto INSN_184CD39F1
                            endif

		                    if ( != 0)
                                goto INSN_184CD3AC5
                            endif

		                    if ( != 0)
                                goto INSN_184CD3AA0
                            endif

		                    if ( != 0)
                                goto INSN_184CD3A78
                            endif

		                    if ( == 0)
                                goto INSN_184CD39F1
                            endif
		                    local48 += 1

		                    INSN_184CD3A78:
		                    local48 += 1

		                    INSN_184CD3AA0:
		                    local48 += 1

		                    INSN_184CD3AC5:
		                    local48 += 1

		                    INSN_184CD3AEA:
		                    local48 += 1

		                    .Dispose()

		                    if (constant186 != 0)
                                goto INSN_184CD40FA
                            endif

		                    if (local48 == 0)
                                goto INSN_184CD3B6A
                            endif
		                    System.Int32 local118 = local48 - 1
		                    local48 = local118

		                    if (constant188 == 0x530)
                                goto INSN_184CD403A
                            endif
		                    if (constant188 == 985) local48 = local118

		                    INSN_184CD3B6A:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		                    System.Boolean boolean13 = .MoveNext()

		                    if (boolean13 == False)
                                goto INSN_184CD3CDB
                            endif
		                      = local3.

		                    System.Boolean boolean14 = .NodeExistsInExposedNodes()

		                    if (boolean14 == False)
                                goto INSN_184CD3BB0
                            endif

		                    if ( != 0)
                                goto INSN_184CD3CB6
                            endif

		                    if ( != 0)
                                goto INSN_184CD3C91
                            endif

		                    if ( != 0)
                                goto INSN_184CD3C69
                            endif

		                    if ( != 0)
                                goto INSN_184CD3C41
                            endif

		                    if ( == 0)
                                goto INSN_184CD3BB0
                            endif
		                    local48 += 1

		                    INSN_184CD3C41:
		                    local48 += 1

		                    INSN_184CD3C69:
		                    local48 += 1

		                    INSN_184CD3C91:
		                    local48 += 1

		                    INSN_184CD3CB6:
		                    local48 += 1

		                    INSN_184CD3CDB:
		                    local48 += 1

		                    .Dispose()

		                    if (constant208 != 0)
                                goto INSN_184CD410B
                            endif

		                    if (local48 == 0)
                                goto INSN_184CD3D5B
                            endif
		                    System.Int32 local136 = local48 - 1
		                    local48 = local136

		                    if (constant210 == 0x530)
                                goto INSN_184CD403A
                            endif
		                    if (constant210 == 0x46F) local48 = local136

		                    INSN_184CD3D5B:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator8 = .GetEnumerator()

		                    System.Boolean boolean15 = .MoveNext()

		                    if (boolean15 == False)
                                goto INSN_184CD3E3F
                            endif
		                      = local3.

		                    System.Boolean boolean16 = .NodeExistsInExposedNodes()

		                    if (boolean16 == False)
                                goto INSN_184CD3DA0
                            endif

		                    if ( != 0)
                                goto INSN_184CD3E17
                            endif

		                    if ( == 0)
                                goto INSN_184CD3DA0
                            endif
		                    local48 += 1

		                    INSN_184CD3E17:
		                    local48 += 1

		                    INSN_184CD3E3F:
		                    local48 += 1

		                    .Dispose()

		                    if (constant227 != 0)
                                goto INSN_184CD411C
                            endif

		                    if (local48 == 0)
                                goto INSN_184CD3EC2
                            endif
		                    System.Int32 local148 = local48 - 1
		                    local48 = local148

		                    if (constant229 == 0x530)
                                goto INSN_184CD403A
                            endif
		                    if (constant229 == 0x4CF) local48 = local148

		                    INSN_184CD3EC2:
		                    ulong local149 = 0

		                    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> exposedBlackboardParameters = .GetExposedBlackboardParameters()

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator9 = .GetEnumerator()
		                    T current = enumerator9.current
		                      = enumerator9.

		                    System.Boolean boolean17 = .MoveNext()

		                    if (boolean17 == False)
                                goto INSN_184CD3FD8
                            endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Boolean NodeExistsInExposedNodes(System.Collections.Generic.List`1<ProjectM.Sequencer.SequenceEditorNode> exposedNodes, System.String nodeGuid)
		ulong local3 = 0
		System.Int32 32 = 32
		System.Int32 _size = exposedNodes._size

		if (local3 < _size)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = exposedNodes._items
		     local7 = _items[]
		      = .

		    [instruction error - managed method being called is null]

		    if (_items == 0)
		        local3 += 1
		         += 8
		    endif
            
		    System.Int64 local9 = 1
		    return local9
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Boolean ParameterExistsInExposedParameters(System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> exposedParameters, System.String parameterGuid)
		ulong local3 = 0
		System.Int32 32 = 32
		System.Int32 _size = exposedParameters._size

		if (local3 < _size)
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = exposedParameters._items
		     local7 = _items[]
		      = .

		    [instruction error - managed method being called is null]

		    if (_items == 0)
		        local3 += 1
		         += 8
		    endif
            
		    System.Int64 local9 = 1
		    return local9
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverrideData
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.ParticleNodeOverride>()

		list..ctor()
		this.ParticleNodeOverrides = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.ScreenShakeNodeOverride> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.ScreenShakeNodeOverride>()

		list2..ctor()
		this.ScreenShakeNodeOverrides = list2
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeNodeOverride> list3 = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeNodeOverride>()

		list3..ctor()
		this.MaterialChangeNodeOverrides = list3
		System.Collections.Generic.List`1<ProjectM.Sequencer.SoundNodeOverride> list4 = new System.Collections.Generic.List`1<ProjectM.Sequencer.SoundNodeOverride>()

		list4..ctor()
		this.SoundNodeOverrides = list4
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride> list5 = new System.Collections.Generic.List`1<ProjectM.Sequencer.AnimationNodeOverride>()

		list5..ctor()
		this.AnimationNodeOverrides = list5
		System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride> list6 = new System.Collections.Generic.List`1<ProjectM.Sequencer.AnimatorParameterNodeOverride>()

		list6..ctor()
		this.AnimatorParameterNodeOverrides = list6
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectNodeOverride> list7 = new System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectNodeOverride>()

		list7..ctor()
		this.FullscreenEffectNodeOverrides = list7
		System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride> list8 = new System.Collections.Generic.List`1<ProjectM.Sequencer.VoiceNodeOverride>()

		list8..ctor()
		this.VoiceNodeOverrides = list8
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameterMapper> list9 = new System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameterMapper>()

		list9..ctor()
		this.BlackboardParameters = list9

		base..ctor()
		return


