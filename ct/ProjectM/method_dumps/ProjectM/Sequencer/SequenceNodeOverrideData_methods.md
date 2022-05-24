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
                goto INSN_183675ECD
            endif

		    if (local3 == 0)
                goto INSN_183675EB2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_183675EB2
            endif
		    return local3

		    INSN_183675EB2:
		    ulong local13 = 0

		    ProjectM.Sequencer.ParticleNodeOverride particleNodeOverride = ProjectM.Sequencer.ParticleNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183675ECD:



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
                    goto INSN_18367602E
                endif
		          = local5.

		        UnityEngine.GameObject gameObject = local5.gameObject
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_1836760C3
            endif

		    if (local6 == 0)
                goto INSN_183676099
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 103)
                goto INSN_183676099
            endif
		    return local6

		    INSN_183676099:
		    return constant19
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1836760C3:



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
                    goto INSN_183676769
                endif

		        System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectData = local2.GetVisualEffectData()
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_183676807
            endif

		    if (local3 == 0)
                goto INSN_1836767D2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 91)
                goto INSN_1836767D2
            endif
		    return local3

		    INSN_1836767D2:
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride>()

		    list..ctor()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183676807:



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
                goto INSN_18367627D
            endif

		    if (local3 == 0)
                goto INSN_183676262
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_183676262
            endif
		    return local3

		    INSN_183676262:
		    ulong local13 = 0

		    ProjectM.Sequencer.ScreenShakeNodeOverride screenShakeNodeOverride = ProjectM.Sequencer.ScreenShakeNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18367627D:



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
                    goto INSN_1836763BF
                endif
		          = local4.
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant20 != 0)
                goto INSN_18367644B
            endif

		    if (local5 == 0)
                goto INSN_183676433
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 87)
                goto INSN_183676433
            endif
		    return constant19

		    INSN_183676433:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18367644B:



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
                    goto INSN_183672834
                endif
		          = local4.
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant19 != 0)
                goto INSN_1836728BB
            endif

		    if (local5 == 0)
                goto INSN_1836728A4
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 87)
                goto INSN_1836728A4
            endif
		    return local5

		    INSN_1836728A4:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1836728BB:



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
                    goto INSN_183675A9C
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_183675B20
            endif

		    if (local3 == 0)
                goto INSN_183675B09
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_183675B09
            endif
		    return local3

		    INSN_183675B09:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183675B20:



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
                    goto INSN_183674F2E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_183674FB2
            endif

		    if (local3 == 0)
                goto INSN_183674F9B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_183674F9B
            endif
		    return local3

		    INSN_183674F9B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183674FB2:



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
                    goto INSN_18367530E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_183675392
            endif

		    if (local3 == 0)
                goto INSN_18367537B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_18367537B
            endif
		    return local3

		    INSN_18367537B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183675392:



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
                    goto INSN_18367511E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_1836751A2
            endif

		    if (local3 == 0)
                goto INSN_18367518B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_18367518B
            endif
		    return local3

		    INSN_18367518B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1836751A2:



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
                    goto INSN_1836756EE
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_183675772
            endif

		    if (local3 == 0)
                goto INSN_18367575B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_18367575B
            endif
		    return local3

		    INSN_18367575B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183675772:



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
                    goto INSN_1836758B0
                endif
		          = local2.
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_18367592F
            endif

		    if (local3 == 0)
                goto INSN_183675919
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 87)
                goto INSN_183675919
            endif
		    return local3

		    INSN_183675919:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18367592F:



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
                    goto INSN_1836754FE
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_183675582
            endif

		    if (local3 == 0)
                goto INSN_18367556B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_18367556B
            endif
		    return local3

		    INSN_18367556B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183675582:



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
                    goto INSN_183675C8E
                endif
		          = local2.

		        ..ctor(local9) //(T value)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_183675D12
            endif

		    if (local3 == 0)
                goto INSN_183675CFB
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 100)
                goto INSN_183675CFB
            endif
		    return local3

		    INSN_183675CFB:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183675D12:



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
                    goto INSN_1836748A4
                endif
		          = local2.
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant19 != 0)
                goto INSN_183674932
            endif

		    if (local3 == 0)
                goto INSN_18367490D
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 91)
                goto INSN_18367490D
            endif
		    return local3

		    INSN_18367490D:
		    System.String empty = System.String.Empty
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183674932:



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
                goto INSN_18367660D
            endif

		    if (local3 == 0)
                goto INSN_1836765F2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_1836765F2
            endif
		    return local3

		    INSN_1836765F2:
		    ulong local13 = 0

		    ProjectM.Sequencer.SoundNodeOverride soundNodeOverride = ProjectM.Sequencer.SoundNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18367660D:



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
                goto INSN_183672A7D
            endif

		    if (local3 == 0)
                goto INSN_183672A62
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_183672A62
            endif
		    return local3

		    INSN_183672A62:
		    ulong local13 = 0

		    ProjectM.Sequencer.AnimationNodeOverride animationNodeOverride = ProjectM.Sequencer.AnimationNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183672A7D:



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
                goto INSN_183672C3D
            endif

		    if (local3 == 0)
                goto INSN_183672C22
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_183672C22
            endif
		    return local3

		    INSN_183672C22:
		    ulong local13 = 0

		    ProjectM.Sequencer.AnimatorParameterNodeOverride animatorParameterNodeOverride = ProjectM.Sequencer.AnimatorParameterNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183672C3D:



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
                goto INSN_18367475D
            endif

		    if (local3 == 0)
                goto INSN_183674742
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_183674742
            endif
		    return local3

		    INSN_183674742:
		    ulong local13 = 0

		    ProjectM.Sequencer.MaterialChangeNodeOverride materialChangeNodeOverride = ProjectM.Sequencer.MaterialChangeNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18367475D:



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
                goto INSN_183673B2D
            endif

		    if (local3 == 0)
                goto INSN_183673B12
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_183673B12
            endif
		    return local3

		    INSN_183673B12:
		    ulong local13 = 0

		    ProjectM.Sequencer.FullscreenEffectNodeOverride fullscreenEffectNodeOverride = ProjectM.Sequencer.FullscreenEffectNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183673B2D:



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
                    goto INSN_183676B1F
                endif
		        local5 += 1

		        INSN_183676B1F:
		          = local5.
		        local5 += 1
		    else
		        local5 += 1
		    endif
            

		    .Dispose()

		    if (constant19 != 0)
                goto INSN_183676BBE
            endif

		    if (local5 == 0)
                goto INSN_183676BA7
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 91)
                goto INSN_183676BA7
            endif
		    return local5

		    INSN_183676BA7:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183676BBE:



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
                goto INSN_1836769CD
            endif

		    if (local3 == 0)
                goto INSN_1836769B2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 78)
                goto INSN_1836769B2
            endif
		    return local3

		    INSN_1836769B2:
		    ulong local13 = 0

		    ProjectM.Sequencer.VoiceNodeOverride voiceNodeOverride = ProjectM.Sequencer.VoiceNodeOverride.CreateDefault()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1836769CD:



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
            goto INSN_183672FF5
        endif

		if ( == 0)
            goto INSN_183672FA4
        endif

		System.Boolean boolean2 = local3.System.IConvertible.ToBoolean()
		System.Int64 local12 =  * 0x5AAAAAD7
		boolean2 -= local12

		INSN_183672FF5:
		local4 += 1

		.Dispose()

		if (constant54 != 0)
            goto INSN_1836738C1
        endif

		if (local4 == 0)
            goto INSN_183673064
        endif
		System.Int32 -1 = 4294967295

		INSN_183673064:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1836730F4
        endif

		if ( == 0)
            goto INSN_1836730A0
        endif

		System.Boolean boolean4 = local3.System.IConvertible.ToBoolean()
		System.Int64 local19 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean4
		boolean2 -= local19

		INSN_1836730F4:
		local14 += 1

		.Dispose()

		if (constant75 != 0)
            goto INSN_1836738D2
        endif

		if (local14 == 0)
            goto INSN_183673166
        endif
		System.Int32 local21 = local14 - 1

		INSN_183673166:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_1836731F7
        endif

		if ( == 0)
            goto INSN_1836731A0
        endif

		System.Boolean boolean6 = local3.System.IConvertible.ToBoolean()
		System.Int64 local26 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean6
		boolean2 -= local26

		INSN_1836731F7:
		local21 += 1

		.Dispose()

		if (constant95 != 0)
            goto INSN_1836738E3
        endif

		if (local21 == 0)
            goto INSN_18367326C
        endif
		System.Int32 local28 = local21 - 1
		local21 = local28
		if ( == 252) local21 = local28

		INSN_18367326C:

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_183673307
        endif

		if ( == 0)
            goto INSN_1836732B0
        endif

		System.Boolean boolean8 = local3.System.IConvertible.ToBoolean()
		System.Int64 local33 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean8
		boolean2 -= local33

		INSN_183673307:
		local21 += 1

		.Dispose()

		if (constant115 != 0)
            goto INSN_1836738F4
        endif

		if (local21 == 0)
            goto INSN_18367337C
        endif
		System.Int32 local35 = local21 - 1
		local21 = local35
		if ( == 327) local21 = local35

		INSN_18367337C:

		System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean9 = .MoveNext()

		if (boolean9 == False)
            goto INSN_183673417
        endif

		if ( == 0)
            goto INSN_1836733C0
        endif

		System.Boolean boolean10 = local3.System.IConvertible.ToBoolean()
		System.Int64 local40 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean10
		boolean2 -= local40

		INSN_183673417:
		local21 += 1

		.Dispose()

		if (constant135 != 0)
            goto INSN_183673905
        endif

		if (local21 == 0)
            goto INSN_18367348C
        endif
		System.Int32 local42 = local21 - 1
		local21 = local42
		if ( == 402) local21 = local42

		INSN_18367348C:

		System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		System.Boolean boolean11 = .MoveNext()

		if (boolean11 == False)
            goto INSN_183673527
        endif

		if ( == 0)
            goto INSN_1836734D0
        endif

		System.Boolean boolean12 = local3.System.IConvertible.ToBoolean()
		System.Int64 local47 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean12
		boolean2 -= local47

		INSN_183673527:
		local21 += 1

		.Dispose()

		if (constant155 != 0)
            goto INSN_183673916
        endif

		if (local21 == 0)
            goto INSN_18367359C
        endif
		System.Int32 local49 = local21 - 1
		local21 = local49
		if ( == 477) local21 = local49

		INSN_18367359C:

		System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		System.Boolean boolean13 = .MoveNext()

		if (boolean13 == False)
            goto INSN_183673637
        endif

		if ( == 0)
            goto INSN_1836735E0
        endif

		System.Boolean boolean14 = local3.System.IConvertible.ToBoolean()
		System.Int64 local54 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean14
		boolean2 -= local54

		INSN_183673637:
		local21 += 1

		.Dispose()

		if (constant175 != 0)
            goto INSN_183673927
        endif

		if (local21 == 0)
            goto INSN_1836736AC
        endif
		System.Int32 local56 = local21 - 1
		local21 = local56
		if ( == 552) local21 = local56

		INSN_1836736AC:

		System.Collections.Generic.List`1/Enumerator<T> enumerator8 = .GetEnumerator()

		System.Boolean boolean15 = .MoveNext()

		if (boolean15 == False)
            goto INSN_183673747
        endif

		if ( == 0)
            goto INSN_1836736F0
        endif

		System.Boolean boolean16 = local3.System.IConvertible.ToBoolean()
		System.Int64 local61 = boolean2 * 0x5AAAAAD7
		boolean2 = boolean16
		boolean2 -= local61

		INSN_183673747:
		local21 += 1

		.Dispose()

		if (constant195 != 0)
            goto INSN_183673938
        endif

		if (local21 == 0)
            goto INSN_1836737B7
        endif
		System.Int32 local63 = local21 - 1
		local21 = local63
		if ( == 627) local21 = local63

		INSN_1836737B7:

		System.Collections.Generic.List`1/Enumerator<T> enumerator9 = .GetEnumerator()
		T current = enumerator9.current
		  = enumerator9.

		System.Boolean boolean17 = .MoveNext()

		if (boolean17 == False)
            goto INSN_18367386E
        endif

		if (boolean17 == False)
            goto INSN_183673800
        endif

		System.Int32 deterministicHash = .GetDeterministicHash()
		System.Int64 local71 = boolean2 * 0x5AAAAAD7
		deterministicHash -= local71

		INSN_18367386E:

		.Dispose()

		if (constant211 != 0)
            goto INSN_183673943
        endif
		local21 = deterministicHash
		return local21
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1836738C1:
		throw new System.NullReferenceException()

		INSN_1836738D2:
		throw new System.NullReferenceException()

		INSN_1836738E3:
		throw new System.NullReferenceException()

		INSN_1836738F4:
		throw new System.NullReferenceException()

		INSN_183673905:
		throw new System.NullReferenceException()

		INSN_183673916:
		throw new System.NullReferenceException()

		INSN_183673927:
		throw new System.NullReferenceException()

		INSN_183673938:

		INSN_183673943:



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
            goto INSN_1836744F0
        endif

		if (local2 == 0)
            goto INSN_183673ECB
        endif
		System.Int32 -1 = 4294967295

		INSN_183673ECB:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_183673F38
        endif

		System.TypeCode typeCode2 = local1.GetTypeCode()

		INSN_183673F38:
		local10 += 1

		.Dispose()

		if (constant69 != 0)
            goto INSN_183674501
        endif

		if (local10 == 0)
            goto INSN_183673F9B
        endif
		System.Int32 local16 = local10 - 1

		INSN_183673F9B:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_18367400D
        endif

		System.TypeCode typeCode3 = local1.GetTypeCode()

		INSN_18367400D:
		local16 += 1

		.Dispose()

		if (constant86 != 0)
            goto INSN_183674512
        endif

		if (local16 == 0)
            goto INSN_183674073
        endif
		System.Int32 local22 = local16 - 1
		local16 = local22
		if ( == 162) local16 = local22

		INSN_183674073:

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_1836740EE
        endif

		System.TypeCode typeCode4 = local1.GetTypeCode()

		INSN_1836740EE:
		local16 += 1

		.Dispose()

		if (constant103 != 0)
            goto INSN_183674523
        endif

		if (local16 == 0)
            goto INSN_183674157
        endif
		System.Int32 local28 = local16 - 1
		local16 = local28
		if ( == 215) local16 = local28

		INSN_183674157:

		System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
            goto INSN_1836741CF
        endif

		System.TypeCode typeCode5 = local1.GetTypeCode()

		INSN_1836741CF:
		local16 += 1

		.Dispose()

		if (constant120 != 0)
            goto INSN_183674534
        endif

		if (local16 == 0)
            goto INSN_183674238
        endif
		System.Int32 local34 = local16 - 1
		local16 = local34
		if ( == 268) local16 = local34

		INSN_183674238:

		System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		System.Boolean boolean6 = .MoveNext()

		if (boolean6 == False)
            goto INSN_1836742BE
        endif

		System.TypeCode typeCode6 = local1.GetTypeCode()

		INSN_1836742BE:
		local16 += 1

		.Dispose()

		if (constant137 != 0)
            goto INSN_183674545
        endif

		if (local16 == 0)
            goto INSN_183674327
        endif
		System.Int32 local40 = local16 - 1
		local16 = local40
		if ( == 321) local16 = local40

		INSN_183674327:

		System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_18367439F
        endif

		System.TypeCode typeCode7 = local1.GetTypeCode()

		INSN_18367439F:
		local16 += 1

		.Dispose()

		if (constant154 != 0)
            goto INSN_183674556
        endif

		if (local16 == 0)
            goto INSN_183674404
        endif
		System.Int32 local46 = local16 - 1
		local16 = local46
		if ( == 374) local16 = local46

		INSN_183674404:

		System.Collections.Generic.List`1/Enumerator<T> enumerator8 = .GetEnumerator()

		System.Boolean boolean8 = .MoveNext()

		if (boolean8 == False)
            goto INSN_18367447E
        endif

		System.TypeCode typeCode8 = local1.GetTypeCode()

		INSN_18367447E:

		.Dispose()

		if (constant170 != 0)
            goto INSN_183674567
        endif

		UnityEngine.GameObject[] gameObjectArray = list.ToArray()
		return gameObjectArray
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1836744F0:
		throw new System.NullReferenceException()

		INSN_183674501:
		throw new System.NullReferenceException()

		INSN_183674512:
		throw new System.NullReferenceException()

		INSN_183674523:
		throw new System.NullReferenceException()

		INSN_183674534:
		throw new System.NullReferenceException()

		INSN_183674545:
		throw new System.NullReferenceException()

		INSN_183674556:
		throw new System.NullReferenceException()

		INSN_183674567:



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
                                goto INSN_183678085
                            endif

		                    if (local4 == 0)
                                goto INSN_1836771E7
                            endif
		                    System.Int32 -1 = 4294967295

		                    if (constant78 == 0x530)
                                goto INSN_18367801A
                            endif

		                    INSN_1836771E7:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                    System.Boolean boolean3 = .MoveNext()

		                    if (boolean3 == False)
                                goto INSN_18367734C
                            endif
		                      = local3.

		                    System.Boolean boolean4 = .NodeExistsInExposedNodes()

		                    if (boolean4 == False)
                                goto INSN_183677221
                            endif

		                    if ( != 0)
                                goto INSN_183677327
                            endif

		                    if ( != 0)
                                goto INSN_183677302
                            endif

		                    if ( != 0)
                                goto INSN_1836772DA
                            endif

		                    if ( != 0)
                                goto INSN_1836772B2
                            endif

		                    if ( == 0)
                                goto INSN_183677221
                            endif
		                    local30 += 1

		                    INSN_1836772B2:
		                    local30 += 1

		                    INSN_1836772DA:
		                    local30 += 1

		                    INSN_183677302:
		                    local30 += 1

		                    INSN_183677327:
		                    local30 += 1

		                    INSN_18367734C:
		                    local30 += 1

		                    .Dispose()

		                    if (constant99 != 0)
                                goto INSN_183678096
                            endif

		                    if (local30 == 0)
                                goto INSN_1836773CC
                            endif
		                    System.Int32 local48 = local30 - 1

		                    if (constant101 == 0x530)
                                goto INSN_18367801A
                            endif

		                    INSN_1836773CC:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                    System.Boolean boolean5 = .MoveNext()

		                    if (boolean5 == False)
                                goto INSN_18367759F
                            endif
		                      = local3.

		                    System.Boolean boolean6 = .NodeExistsInExposedNodes()

		                    if (boolean6 == False)
                                goto INSN_183677410
                            endif

		                    if ( != 0)
                                goto INSN_18367757A
                            endif

		                    if ( != 0)
                                goto INSN_183677555
                            endif

		                    if ( != 0)
                                goto INSN_18367752D
                            endif

		                    if ( != 0)
                                goto INSN_183677505
                            endif

		                    if ( != 0)
                                goto INSN_1836774DD
                            endif

		                    if ( != 0)
                                goto INSN_1836774B5
                            endif

		                    if ( == 0)
                                goto INSN_183677410
                            endif
		                    local48 += 1

		                    INSN_1836774B5:
		                    local48 += 1

		                    INSN_1836774DD:
		                    local48 += 1

		                    INSN_183677505:
		                    local48 += 1

		                    INSN_18367752D:
		                    local48 += 1

		                    INSN_183677555:
		                    local48 += 1

		                    INSN_18367757A:
		                    local48 += 1

		                    INSN_18367759F:
		                    local48 += 1

		                    .Dispose()

		                    if (constant123 != 0)
                                goto INSN_1836780A7
                            endif

		                    if (local48 == 0)
                                goto INSN_18367761F
                            endif
		                    System.Int32 local70 = local48 - 1
		                    local48 = local70

		                    if (constant125 == 0x530)
                                goto INSN_18367801A
                            endif
		                    if (constant125 == 586) local48 = local70

		                    INSN_18367761F:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		                    System.Boolean boolean7 = .MoveNext()

		                    if (boolean7 == False)
                                goto INSN_18367778B
                            endif
		                      = local3.

		                    System.Boolean boolean8 = .NodeExistsInExposedNodes()

		                    if (boolean8 == False)
                                goto INSN_183677660
                            endif

		                    if ( != 0)
                                goto INSN_183677766
                            endif

		                    if ( != 0)
                                goto INSN_183677741
                            endif

		                    if ( != 0)
                                goto INSN_183677719
                            endif

		                    if ( != 0)
                                goto INSN_1836776F1
                            endif

		                    if ( == 0)
                                goto INSN_183677660
                            endif
		                    local48 += 1

		                    INSN_1836776F1:
		                    local48 += 1

		                    INSN_183677719:
		                    local48 += 1

		                    INSN_183677741:
		                    local48 += 1

		                    INSN_183677766:
		                    local48 += 1

		                    INSN_18367778B:
		                    local48 += 1

		                    .Dispose()

		                    if (constant145 != 0)
                                goto INSN_1836780B8
                            endif

		                    if (local48 == 0)
                                goto INSN_18367780B
                            endif
		                    System.Int32 local88 = local48 - 1
		                    local48 = local88

		                    if (constant147 == 0x530)
                                goto INSN_18367801A
                            endif
		                    if (constant147 == 736) local48 = local88

		                    INSN_18367780B:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		                    System.Boolean boolean9 = .MoveNext()

		                    if (boolean9 == False)
                                goto INSN_183677917
                            endif
		                      = local3.

		                    System.Boolean boolean10 = .NodeExistsInExposedNodes()

		                    if (boolean10 == False)
                                goto INSN_183677850
                            endif

		                    if ( != 0)
                                goto INSN_1836778F2
                            endif

		                    if ( != 0)
                                goto INSN_1836778CD
                            endif

		                    if ( == 0)
                                goto INSN_183677850
                            endif
		                    local48 += 1

		                    INSN_1836778CD:
		                    local48 += 1

		                    INSN_1836778F2:
		                    local48 += 1

		                    INSN_183677917:
		                    local48 += 1

		                    .Dispose()

		                    if (constant165 != 0)
                                goto INSN_1836780C9
                            endif

		                    if (local48 == 0)
                                goto INSN_183677997
                            endif
		                    System.Int32 local102 = local48 - 1
		                    local48 = local102

		                    if (constant167 == 0x530)
                                goto INSN_18367801A
                            endif
		                    if (constant167 == 852) local48 = local102

		                    INSN_183677997:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		                    System.Boolean boolean11 = .MoveNext()

		                    if (boolean11 == False)
                                goto INSN_183677ACA
                            endif
		                      = local3.

		                    System.Boolean boolean12 = .NodeExistsInExposedNodes()

		                    if (boolean12 == False)
                                goto INSN_1836779D1
                            endif

		                    if ( != 0)
                                goto INSN_183677AA5
                            endif

		                    if ( != 0)
                                goto INSN_183677A80
                            endif

		                    if ( != 0)
                                goto INSN_183677A58
                            endif

		                    if ( == 0)
                                goto INSN_1836779D1
                            endif
		                    local48 += 1

		                    INSN_183677A58:
		                    local48 += 1

		                    INSN_183677A80:
		                    local48 += 1

		                    INSN_183677AA5:
		                    local48 += 1

		                    INSN_183677ACA:
		                    local48 += 1

		                    .Dispose()

		                    if (constant186 != 0)
                                goto INSN_1836780DA
                            endif

		                    if (local48 == 0)
                                goto INSN_183677B4A
                            endif
		                    System.Int32 local118 = local48 - 1
		                    local48 = local118

		                    if (constant188 == 0x530)
                                goto INSN_18367801A
                            endif
		                    if (constant188 == 985) local48 = local118

		                    INSN_183677B4A:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator7 = .GetEnumerator()

		                    System.Boolean boolean13 = .MoveNext()

		                    if (boolean13 == False)
                                goto INSN_183677CBB
                            endif
		                      = local3.

		                    System.Boolean boolean14 = .NodeExistsInExposedNodes()

		                    if (boolean14 == False)
                                goto INSN_183677B90
                            endif

		                    if ( != 0)
                                goto INSN_183677C96
                            endif

		                    if ( != 0)
                                goto INSN_183677C71
                            endif

		                    if ( != 0)
                                goto INSN_183677C49
                            endif

		                    if ( != 0)
                                goto INSN_183677C21
                            endif

		                    if ( == 0)
                                goto INSN_183677B90
                            endif
		                    local48 += 1

		                    INSN_183677C21:
		                    local48 += 1

		                    INSN_183677C49:
		                    local48 += 1

		                    INSN_183677C71:
		                    local48 += 1

		                    INSN_183677C96:
		                    local48 += 1

		                    INSN_183677CBB:
		                    local48 += 1

		                    .Dispose()

		                    if (constant208 != 0)
                                goto INSN_1836780EB
                            endif

		                    if (local48 == 0)
                                goto INSN_183677D3B
                            endif
		                    System.Int32 local136 = local48 - 1
		                    local48 = local136

		                    if (constant210 == 0x530)
                                goto INSN_18367801A
                            endif
		                    if (constant210 == 0x46F) local48 = local136

		                    INSN_183677D3B:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator8 = .GetEnumerator()

		                    System.Boolean boolean15 = .MoveNext()

		                    if (boolean15 == False)
                                goto INSN_183677E1F
                            endif
		                      = local3.

		                    System.Boolean boolean16 = .NodeExistsInExposedNodes()

		                    if (boolean16 == False)
                                goto INSN_183677D80
                            endif

		                    if ( != 0)
                                goto INSN_183677DF7
                            endif

		                    if ( == 0)
                                goto INSN_183677D80
                            endif
		                    local48 += 1

		                    INSN_183677DF7:
		                    local48 += 1

		                    INSN_183677E1F:
		                    local48 += 1

		                    .Dispose()

		                    if (constant227 != 0)
                                goto INSN_1836780FC
                            endif

		                    if (local48 == 0)
                                goto INSN_183677EA2
                            endif
		                    System.Int32 local148 = local48 - 1
		                    local48 = local148

		                    if (constant229 == 0x530)
                                goto INSN_18367801A
                            endif
		                    if (constant229 == 0x4CF) local48 = local148

		                    INSN_183677EA2:
		                    ulong local149 = 0

		                    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> exposedBlackboardParameters = .GetExposedBlackboardParameters()

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator9 = .GetEnumerator()
		                    T current = enumerator9.current
		                      = enumerator9.

		                    System.Boolean boolean17 = .MoveNext()

		                    if (boolean17 == False)
                                goto INSN_183677FB8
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


