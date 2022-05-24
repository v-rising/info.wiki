Type: UpdatePresentationPostGraphSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	System.Void OnCreate()
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ThisFrameParticles = 
		this._ThisFrameParticles.VisualEffects = 
		System.Int32 4 = 4
		this._ThisFrameParticles.LineRenderers = 
		this._ThisFrameParticles.Entities = 

		..ctor(4) //(Allocator allocator)
		ulong local5 = 0
		this._LastFrameParticles = 
		this._LastFrameParticles.VisualEffects = 
		System.Int32 4 = 4
		this._LastFrameParticles.LineRenderers = 
		this._LastFrameParticles.Entities = 

		..ctor(4) //(Allocator allocator)
		this._ParticlePrefabsToWarmup = local5
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ThisFrameSounds = local5
		System.Int32 4 = 4
		this._ThisFrameSounds.Parameters = 
		this._ThisFrameSounds.Entities = local5

		..ctor(4) //(Allocator allocator)
		this._LastFrameSounds = local5
		ulong local10 = 0
		this._LastFrameSounds.Parameters = 
		System.Int32 4 = 4
		this._LastFrameSounds.Entities = local5

		..ctor(4) //(Allocator allocator)
		ulong local12 = 0
		this._ThisFrameAdditionalMaterialData = local10
		System.Int32 4 = 4
		this._ThisFrameAdditionalMaterialData.Entities = local10

		..ctor(4) //(Allocator allocator)
		this._LastFrameAdditionalMaterialData = local12
		System.Int32 4 = 4
		this._LastFrameAdditionalMaterialData.Entities = local12

		..ctor(4) //(Allocator allocator)
		this._ThisFrameVoiceEvents = local12
		System.Int32 4 = 4
		this._ThisFrameVoiceEvents.VoiceInstances = local12

		..ctor(4) //(Allocator allocator)
		ulong local18 = 0
		this._LastFrameVoiceEvents = local12
		System.Int32 4 = 4
		this._LastFrameVoiceEvents.VoiceInstances = local12

		..ctor(4) //(Allocator allocator)
		this._VolumeProfileOutput = local18

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[8]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local21[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.SequencerParticle>()
		local21[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local21[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local21[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.NonUniformScale>()
		local21[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.VisualEffectParameterElement>()
		local21[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.LineRendererPositionElement>()
		local21[6] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Sequencer.InstantiateParticleSystem>()
		local21[7] = componentType8

		Unity.Entities.Entity entity = .CreateEntity(local21) //(ComponentType[] types)
		this._ParticlePrefab = entity

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local34 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local34[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local34[1] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local34[2] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventParameterBuffer>()
		local34[3] = componentType12

		Unity.Entities.Entity entity2 = .CreateEntity(local34) //(ComponentType[] types)
		this._SoundPrefab = entity2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	System.Void OnDestroy()
		ulong local1 = 0

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    System.Boolean isValid = .isValid()

		    if (isValid != False)
		        System.Int32 1 = 1

		        FMOD.RESULT rESULT = .stop(1) //(STOP_MODE mode)

		        FMOD.RESULT rESULT2 = .release()
		    endif
            
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.HybridCameraData>()

		if (boolean == False)
		    System.Int32 2 = 2

		    ..ctor()
		else

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.DynamicBuffer`1<ProjectM.HybridCameraFrustumPlanes> buffer = .GetBuffer<ProjectM.HybridCameraFrustumPlanes>()

		    Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float4> dynamicBuffer = .Reinterpret<Unity.Mathematics.float4>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		    System.Int64 local25 = 1
		endif
        

		System.Boolean boolean2 = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean2 == False)
            goto INSN_184797844
        endif

		Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		INSN_184797844:
		ulong local29 = 0

		[instruction error - managed method being called is null]

		if (local29 == 0)
            goto INSN_18479789E
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		INSN_18479789E:
		ulong local35 = 0

		System.Boolean boolean3 = base.HasSingleton<ProjectM.HybridCameraData>()

		if (boolean3 == False)
            goto INSN_184797983
        endif

		ProjectM.HybridCameraData singleton = .GetSingleton<ProjectM.HybridCameraData>()
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		INSN_184797983:
		ulong local43 = 0
		ulong local44 = 0

		System.Int32 frameCount = UnityEngine.Time.frameCount

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.World world = .World

		Unity.Core.TimeData time = world.Time

		.Clear()

		.Clear()

		.Clear()

		Unity.Entities.World world2 = base.World

		ProjectM.Sequencer.MaterialChangeSystem existingSystem = world2.GetExistingSystem<ProjectM.Sequencer.MaterialChangeSystem>()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry> _MaterialEntries = existingSystem._MaterialEntries

		Unity.Entities.World world3 = base.World

		ProjectM.Sequencer.MaterialPropertySystem orCreateSystem = world3.GetOrCreateSystem<ProjectM.Sequencer.MaterialPropertySystem>()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry> _Entries = orCreateSystem._Entries

		Unity.Entities.World world4 = base.World

		ProjectM.Sequencer.ZoomModifierSystem existingSystem2 = world4.GetExistingSystem<ProjectM.Sequencer.ZoomModifierSystem>()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier> _ZoomModifiers = existingSystem2._ZoomModifiers

		System.Boolean boolean4 = base.HasSingleton<ProjectM.CameraTarget>()

		if (boolean4 == False)
            goto INSN_184797B02
        endif

		ProjectM.CameraTarget singleton2 = .GetSingleton<ProjectM.CameraTarget>()

		INSN_184797B02:
		ulong local68 = 0

		Unity.Entities.World world5 = base.World

		ProjectM.Sequencer.SequencerEntityAssociationSystem existingSystem3 = world5.GetExistingSystem<ProjectM.Sequencer.SequencerEntityAssociationSystem>()
		Unity.Collections.NativeReference`1<System.Int32> idCounter = existingSystem3.IdCounter
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VisualEffectOutput> visualEffects = this._ThisFrameParticles.VisualEffects
		Unity.Collections.NativeList`1<ProjectM.Sequencer.LineRendererOutput> lineRenderers = this._ThisFrameParticles.LineRenderers
		ProjectM.Sequencer.ParticleData _ThisFrameParticles = this._ThisFrameParticles
		Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference> _ParticlePrefabsToWarmup = this._ParticlePrefabsToWarmup
		ProjectM.Sequencer.AdditionalMaterialData _ThisFrameAdditionalMaterialData = this._ThisFrameAdditionalMaterialData

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CanOutputEntity_entityQuery = this.<>CanOutputEntity_entityQuery
		ulong local89 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_184797C12
        endif
		 += 8

		INSN_184797C12:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CanOutputEntity_profilerMarker = this.<>CanOutputEntity_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant98 != 0)
            goto INSN_1847981DD
        endif

		if (local25 == 0)
            goto INSN_184797CA4
        endif
		System.UInt32 local96 = local25 - 1

		INSN_184797CA4:

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateParticles()

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateAdditionalMaterials(entityManager6, _ThisFrameAdditionalMaterialData, _ThisFrameAdditionalMaterialData, idCounter) //(EntityManager entityManager, AdditionalMaterialData thisFrame, AdditionalMaterialData lastFrame, NativeReference`1 entityAssociationIdCounter)

		entityManager6.Clear()

		entityManager6.Clear()

		entityManager6.Clear()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local112 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_184797EC9
        endif
		 += 8

		INSN_184797EC9:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant121 != 0)
            goto INSN_1847981E8
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateSounds()

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateVoiceEvents()
		ulong local125 = 0

		System.Int32 length = _ThisFrameAdditionalMaterialData.Length

		if (length <= 0)
            goto INSN_1847981A0
        endif

		T item = .Item
		  = .

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		Stunlock.Sequencer.SequenceAssetReferences componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<Stunlock.Sequencer.SequenceAssetReferences>()
		System.Collections.Generic.List`1<UnityEngine.Object> objects = componentData2.Objects
		ulong local133 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = objects._items
		T t = _items[]

		if (t == 0)
            goto INSN_1847980EE
        endif

		if (t == 0)
            goto INSN_1847981FF
        endif

		INSN_1847980EE:

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		Unity.Entities.World world6 = .World

		ProjectM.Sequencer.FullscreenEffectSystem existingSystem4 = world6.GetExistingSystem<ProjectM.Sequencer.FullscreenEffectSystem>()

		existingSystem4.AddFullscreenEffect()
		local125 += 1

		System.Int32 length2 = existingSystem4.Length

		INSN_1847981A0:
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()

		INSN_1847981DD:

		INSN_1847981E8:

		INSN_1847981FF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateParticleEvent(ProjectM.Sequencer.ParticleEvent& particleEvent, Stunlock.Sequencer.InputData& input, Stunlock.Sequencer.UpdateData& updateData, Unity.Collections.NativeList`1<ProjectM.Sequencer.VisualEffectOutput> visualEffectOutputs, Unity.Collections.NativeList`1<ProjectM.Sequencer.LineRendererOutput> lineRendererOutputs, Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleOutput> particleOutputs, Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference> warmupPrefabs)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 88 = 88
		System.Int32 prefabAssetIndex = particleEvent.PrefabAssetIndex
		ulong local11 = 0

		if (prefabAssetIndex != -1)

		    if (input.Hidden == local11)

		        if (input.HiddenInFly == local11)
		            //UNKNOWN CLASS OFFSET READ HERE

		            if (constant25 == 0)
		                Unity.Entities.Entity sequencerEntity = input.SequencerEntity

		                .Add()
		            endif
                    

		            if (constant25 != 1)
                        goto INSN_1847994AC
                    endif
		            System.Int32 currentFrame = input.CurrentFrame

		            System.Boolean boolean = .RanLastFrame(currentFrame) //(Int32 currentFrame)

		            if (boolean != False)
                        goto INSN_184799099
                    endif
		            . = 4294967295

		            INSN_184799099:

		            Unity.Mathematics.float3 float3 = .Read<Unity.Mathematics.float3>()
		            System.Single single = float3.z

		            Unity.Mathematics.quaternion quaternion = .Read<Unity.Mathematics.quaternion>()

		            Unity.Mathematics.float3 float32 = .Read<Unity.Mathematics.float3>()
		            System.Single single2 = updateData.CameraPosition.z

		            if (single2 <= 0)
                        goto INSN_1847991B4
                    endif
		            Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = updateData.FrustumPlanes

		            System.Boolean isSphereInsideFrustum = ProjectM.HybridCameraFrustumPlanes.IsSphereInsideFrustum()

		            if (isSphereInsideFrustum == False)
                        goto INSN_1847994AC
                    endif

		            INSN_1847991B4:

		            if ( != local8)
                        goto INSN_1847991D1
                    endif

		            if ( != 0xFFFFFFFFFFFFFFFF)
                        goto INSN_1847991D1
                    endif

		            if (frustumPlanes > particleEvent.CullingDuration)
                        goto INSN_1847994AC
                    endif

		            INSN_1847991D1:

		            System.Int32 length = visualEffectOutputs.Length

		            System.Int32 length2 = visualEffectOutputs.Length

		            if ( <= local8)
                        goto INSN_184799404
                    endif

		            ProjectM.Sequencer.VisualEffectBlob item = .Item
		            ulong local38 = 0
		            Stunlock.Sequencer.BlackboardRegisterType blackboardValueType = item.BlackboardValueType

		            if (blackboardValueType > 10)
                        goto INSN_1847994E5
                    endif
		            System.Int32 local40 = blackboardValueType.value__
		            local8 += constant51
		            Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		            System.Single single3 = item.Read<System.Single>(blackboard) //(Blackboard blackboard)
		            single = single3

		            .Float1Value = single
		            Stunlock.Sequencer.Blackboard blackboard2 = input.Blackboard

		            Unity.Mathematics.float2 float2 = item.Read<Unity.Mathematics.float2>(blackboard2) //(Blackboard blackboard)

		            .Float2Value = float2

		            Unity.Mathematics.float3 float33 = .Read<Unity.Mathematics.float3>()
		            System.Single single4 = float33.z

		            [instruction error - managed method being called is null]

		            Unity.Mathematics.float4 float4 = .Read<Unity.Mathematics.float4>()

		            [instruction error - managed method being called is null]
		            Stunlock.Sequencer.Blackboard blackboard3 = input.Blackboard

		            System.Int32 int32 = item.Read<System.Int32>(blackboard3) //(Blackboard blackboard)

		            [instruction error - managed method being called is null]
		            Stunlock.Sequencer.Blackboard blackboard4 = input.Blackboard

		            System.Boolean boolean2 = item.Read<System.Boolean>(blackboard4) //(Blackboard blackboard)

		            .BoolValue = boolean2
		              = item.

		            .Add()
		            local8 += 1

		            INSN_184799404:

		            if ( <= local8)
                        goto INSN_184799477
                    endif

		            ProjectM.Sequencer.LineRendererBlob item2 = .Item
		            System.Int32 positionIndex = item2.PositionIndex
		            System.Int32 lineRendererIndex = item2.LineRendererIndex

		            Unity.Mathematics.float3 float34 = .Read<Unity.Mathematics.float3>()
		            System.Single single5 = float34.z

		            visualEffectOutputs.Add()
		            local8 += 1

		            INSN_184799477:

		            System.Int32 length3 = visualEffectOutputs.Length

		            visualEffectOutputs.Add()
		        endif
                
		    endif
            
		    return

		    INSN_1847994E5:
		    System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		    argumentOutOfRangeException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateAdditionalMaterial(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.AdditionalMaterialEvent& additionalMaterialEvent, Stunlock.Sequencer.InputData& input, Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialOutput> additionalMaterials)
		ulong local4 = 0

		if (additionalMaterialEvent.MaterialAssetIndex != -1)

		    if (input.Hidden == local4)

		        if (input.HiddenInFly == local4)
		            System.Int32 currentFrame = input.CurrentFrame

		            System.Boolean boolean = .RanLastFrame(currentFrame) //(Int32 currentFrame)

		            if (boolean == False)
		            endif
                    
		            Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		            Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		            System.Boolean boolean2 = .Exists(entity) //(Entity entity)

		            if (boolean2 == False)
                        goto INSN_1847987A7
                    endif
		            System.Int32 materialAssetIndex = additionalMaterialEvent.MaterialAssetIndex
		            Unity.Entities.Entity sequencerEntity = input.SequencerEntity
		            System.Int32 rendererMask = additionalMaterialEvent.RendererMask
		            System.Int32 importance = additionalMaterialEvent.Importance
		            System.Boolean copyBaseMap = additionalMaterialEvent.CopyBaseMap
		            System.Boolean copyNormalMap = additionalMaterialEvent.CopyNormalMap
		            UnityEngine.Rendering.ShadowCastingMode shadowCastingMode = additionalMaterialEvent.ShadowCastingMode
		            Stunlock.Sequencer.BlackboardParameterRuntime outputEntityParameter = additionalMaterialEvent.OutputEntityParameter

		            System.Int32 length = additionalMaterials.Length

		            additionalMaterials.Add()
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateVolumeProfile(ProjectM.Sequencer.VolumeProfileEvent& volumeProfileEvent, Stunlock.Sequencer.InputData& input, Stunlock.Sequencer.UpdateData& updateData, Unity.Collections.NativeList`1<ProjectM.Sequencer.VolumeProfileOutput> volumeProfileOutput)
		ulong local4 = 0

		if (input.Hidden == local4)

		    if (volumeProfileEvent.VolumeProfileAssetIndex != -1)

		        if (volumeProfileEvent.FullscreenEffectType == 0)
		            Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		            Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		            [instruction error - managed method being called is null]

		            if (entity != 0)
                        goto INSN_18479B63D
                    endif

		            [instruction error - managed method being called is null]

		            if (entity != 0)
                        goto INSN_18479B63D
                    endif
		        endif
                
		        Stunlock.Sequencer.Blackboard blackboard2 = input.Blackboard

		        System.Int32 int32 = .Read<System.Int32>(blackboard2) //(Blackboard blackboard)
		        ulong local15 = 0

		        [instruction error - managed method being called is null]
		        Stunlock.Sequencer.Blackboard blackboard3 = input.Blackboard
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Single single = .Read<System.Single>(blackboard3) //(Blackboard blackboard)
		        Stunlock.Sequencer.Blackboard blackboard4 = input.Blackboard

		        System.Single single2 = .Read<System.Single>(blackboard4) //(Blackboard blackboard)
		        Stunlock.Sequencer.Blackboard blackboard5 = input.Blackboard

		        System.Single single3 = .Read<System.Single>(blackboard5) //(Blackboard blackboard)

		        volumeProfileOutput.Add(local4) //(T& value)

		        INSN_18479B63D:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateVoiceEvent(ProjectM.Sequencer.VoiceEvent& voiceEvent, Stunlock.Sequencer.InputData& input, Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceEventOutput> thisFrameVoiceEvents)
		ulong local3 = 0

		if (input.Hidden == local3)
		    System.Int32 currentFrame = input.CurrentFrame

		    System.Boolean boolean = .RanLastFrame(currentFrame) //(Int32 currentFrame)

		    if (boolean == False)
		        . = 4294967295
		    endif
            

		    Unity.Mathematics.float3 float3 = .Read<Unity.Mathematics.float3>()
		    Stunlock.Sequencer.Blackboard blackboard = input.Blackboard
		    System.Single single = float3.z

		    Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)
		    ProjectM.PrefabGUID voiceType = voiceEvent.VoiceType

		    System.Int32 length = thisFrameVoiceEvents.Length

		    thisFrameVoiceEvents.Add(local3) //(T& value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateMaterialChangeEvent(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.MaterialChangeEvent& materialChangeEvent, Stunlock.Sequencer.InputData& input, Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry> materialChanges)
		ulong local4 = 0

		if (materialChangeEvent.MaterialAssetIndex != -1)

		    if (input.Hidden == local4)

		        if (input.HiddenInFly == local4)
		            Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		            Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		            System.Boolean boolean = .Exists(entity) //(Entity entity)

		            if (boolean != False)
		                Unity.Entities.Entity sequencerEntity = input.SequencerEntity
		                System.Int32 materialAssetIndex = materialChangeEvent.MaterialAssetIndex
		                System.Int32 rendererMask = materialChangeEvent.RendererMask
		                System.Int32 importance = materialChangeEvent.Importance
		                System.Boolean copyNormalMap = materialChangeEvent.CopyNormalMap
		                System.Boolean copyBaseMap = materialChangeEvent.CopyBaseMap
		                UnityEngine.Rendering.ShadowCastingMode shadowCastingMode = materialChangeEvent.ShadowCastingMode

		                materialChanges.Add()
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateMaterialPropertyEvent(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.MaterialPropertyEvent& materialPropertyEvent, Stunlock.Sequencer.InputData& input, Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry> materialProperties)
		System.Int32 112 = 112

		if (input.Hidden == False)

		    if (input.HiddenInFly == False)
		        Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		        Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		        System.Boolean boolean = .Exists(entity) //(Entity entity)

		        if (boolean != False)
		            System.Int32 importance = materialPropertyEvent.Importance

		            Unity.Mathematics.float4 float4 = .Read<Unity.Mathematics.float4>()
		            Stunlock.Sequencer.Blackboard blackboard2 = input.Blackboard

		            System.Single single = .Read<System.Single>(blackboard2) //(Blackboard blackboard)
		              = materialPropertyEvent.
		            ProjectM.Sequencer.MaterialPropertyTypeEnum materialPropertyType = materialPropertyEvent.MaterialPropertyType
		            System.Int32 rendererMask = materialPropertyEvent.RendererMask
		            Unity.Collections.FixedString64 customProperty = materialPropertyEvent.CustomProperty
		            System.Boolean useCustomProperty = materialPropertyEvent.UseCustomProperty
		            System.Byte byte0014 = materialPropertyEvent.CustomProperty.bytes.offset0016.byte0014
		            ProjectM.Sequencer.SupportedDotsProperty property = materialPropertyEvent.Property
		            System.Byte byte00142 = materialPropertyEvent.CustomProperty.bytes.offset0032.byte0014

		            materialProperties.Add()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateZoomModifierEvent(ProjectM.CameraTarget& cameraTargetSingleton, ProjectM.Sequencer.ZoomModifierEvent& zoomModifierEvent, Stunlock.Sequencer.InputData& input, Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier> zoomModifiers)
		ulong local4 = 0

		if (input.Hidden == local4)
		    Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		    System.Single single = .Read<System.Single>(blackboard) //(Blackboard blackboard)

		    [instruction error - managed method being called is null]

		    if (constant6 == 0)

		        if (single > 1)
		        endif
                
		    endif
            

		    [instruction error - managed method being called is null]

		    if (constant6 != 0)
                goto INSN_18479B83B
            endif
		    ulong local9 = 0

		    if (local9 > single)
                goto INSN_18479B83B
            endif

		    if (single <= local9)
                goto INSN_18479B83B
            endif
		    Stunlock.Sequencer.Blackboard blackboard2 = input.Blackboard

		    Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard2) //(Blackboard blackboard)

		    [instruction error - managed method being called is null]

		    if (entity == 0)
                goto INSN_18479B793
            endif

		    INSN_18479B793:

		    [instruction error - managed method being called is null]

		    if (entity == 0)
                goto INSN_18479B836
            endif
		    System.Int32 importance = zoomModifierEvent.Importance
		    Stunlock.Sequencer.Blackboard blackboard3 = input.Blackboard

		    System.Single single2 = .Read<System.Single>(blackboard3) //(Blackboard blackboard)
		    Stunlock.Sequencer.Blackboard blackboard4 = input.Blackboard

		    System.Single single3 = .Read<System.Single>(blackboard4) //(Blackboard blackboard)
		    Stunlock.Sequencer.Blackboard blackboard5 = input.Blackboard

		    System.Single single4 = .Read<System.Single>(blackboard5) //(Blackboard blackboard)
		    Stunlock.Sequencer.Blackboard blackboard6 = input.Blackboard

		    System.Single single5 = .Read<System.Single>(blackboard6) //(Blackboard blackboard)

		    zoomModifiers.Add()

		    INSN_18479B836:

		    INSN_18479B83B:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateSoundEvent(ProjectM.Sequencer.SoundEvent& soundEvent, Stunlock.Sequencer.InputData& input, Stunlock.Sequencer.UpdateData& updateData, Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundOutput> soundOutputs, Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput> soundParameterOutputs)
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]

		if (local6 == 0)

		    if (input.Hidden == local7)

		        if (input.HiddenInFly == local7)
		            System.Int32 currentFrame = input.CurrentFrame

		            System.Boolean boolean = .RanLastFrame(currentFrame) //(Int32 currentFrame)

		            if (boolean == False)
		                . = 4294967295
		            endif
                    

		            if (soundEvent.SoundPlayMode != 1)
                        goto INSN_18479A2B9
                    endif
		            Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		            Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		            [instruction error - managed method being called is null]

		            if (entity != 0)
                        goto INSN_18479A455
                    endif

		            [instruction error - managed method being called is null]

		            if (entity != 0)
                        goto INSN_18479A455
                    endif

		            INSN_18479A2B9:
		            Stunlock.Sequencer.Blackboard blackboard2 = input.Blackboard

		            System.Boolean boolean2 = .Read<System.Boolean>(blackboard2) //(Blackboard blackboard)

		            if (boolean2 != False)
                        goto INSN_18479A2EE
                    endif
		            Stunlock.Sequencer.Blackboard blackboard3 = input.Blackboard

		            System.Boolean boolean3 = .Read<System.Boolean>(blackboard3) //(Blackboard blackboard)
		             += 3

		            INSN_18479A2EE:
		            Unity.Entities.Entity sequencerEntity = input.SequencerEntity

		            Unity.Mathematics.float3 float3 = .Read<Unity.Mathematics.float3>()
		            Stunlock.Sequencer.Blackboard blackboard4 = input.Blackboard

		            System.Single single = .Read<System.Single>(blackboard4) //(Blackboard blackboard)
		            Stunlock.Sequencer.Blackboard blackboard5 = input.Blackboard

		            System.Single single2 = .Read<System.Single>(blackboard5) //(Blackboard blackboard)
		            Stunlock.Sequencer.Blackboard blackboard6 = input.Blackboard

		            System.Single single3 = .Read<System.Single>(blackboard6) //(Blackboard blackboard)
		            Stunlock.Sequencer.Blackboard blackboard7 = input.Blackboard

		            System.Single single4 = .Read<System.Single>(blackboard7) //(Blackboard blackboard)

		            System.Int32 length = updateData.Length

		            System.Int32 length2 = soundOutputs.Length

		            soundOutputs.Add()

		            if ( <= local7)
                        goto INSN_18479A455
                    endif

		            ProjectM.Sequencer.SoundParameterRuntime item = .Item
		            Stunlock.Sequencer.Blackboard blackboard8 = input.Blackboard
		              = item.
		              = item.
		              = item.

		            System.Single single5 = .Read<System.Single>(blackboard8) //(Blackboard blackboard)

		            updateData.Add()
		            local7 += 1
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateSounds(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.SoundData thisFrame, ProjectM.Sequencer.SoundData lastFrame, Unity.Entities.Entity soundPrefab)
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 length = thisFrame.Length

		if (length > 0)
		    ulong local7 = 0

		    .Add(local7) //(T& value)
		    local5 += 1

		    System.Int32 length2 = thisFrame.Length
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = thisFrame.AsArray()

		System.Int32 length3 = thisFrame.Length

		if (length3 <= 0)
            goto INSN_18479ABA9
        endif
		ulong local11 = 0

		ProjectM.Sequencer.SoundOutput soundOutput = thisFrame.ElementAt(local5) //(Int32 index)
		System.Int32 lastFrameOutputIndex = soundOutput.LastFrameOutputIndex

		if (lastFrameOutputIndex == -1)
            goto INSN_18479A72B
        endif

		Unity.Entities.Entity item = .Item
		System.Int32 lastFrameOutputIndex2 = soundOutput.LastFrameOutputIndex
		ulong local16 = 0

		.set_Item(lastFrameOutputIndex2, local16) //(Int32 index, T value)
		ulong local18 = 0

		INSN_18479A72B:

		Unity.Entities.Entity entity = .Instantiate(soundPrefab) //(Entity srcEntity)
		ProjectM.Audio.StudioEventStopModeEnum stopMode = soundOutput.StopMode

		ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()
		System.Single volume = soundOutput.Volume

		if (local11 >= volume)
            goto INSN_18479A790
        endif

		..ctor()

		INSN_18479A790:
		ulong local25 = 0
		System.Single pitch = soundOutput.Pitch

		if (local11 >= pitch)
            goto INSN_18479A7C0
        endif

		..ctor()

		INSN_18479A7C0:
		ulong local27 = 0
		System.Single minDistance = soundOutput.MinDistance

		if (local11 >= minDistance)
            goto INSN_18479A7F0
        endif

		..ctor()

		INSN_18479A7F0:
		ulong local29 = 0
		System.Single maxDistance = soundOutput.MaxDistance

		if (local11 >= maxDistance)
            goto INSN_18479A820
        endif

		..ctor()

		INSN_18479A820:

		.SetComponentData<ProjectM.Audio.StudioEvent>()

		System.Boolean boolean = .Exists(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_18479AB2A
        endif

		if (lastFrameOutputIndex == -1)
            goto INSN_18479A8F7
        endif

		ProjectM.Sequencer.SoundOutput elementAsRef = SLSNativeArrayExtensions.GetElementAsRef<ProjectM.Sequencer.SoundOutput>()

		if (lastFrameOutputIndex != -1)
            goto INSN_18479A8EA
        endif

		if (lastFrameOutputIndex != -1)
            goto INSN_18479A8EA
        endif

		if (lastFrameOutputIndex == -1)
            goto INSN_18479A8EF
        endif

		INSN_18479A8EA:
		System.Int64 local40 = 1

		INSN_18479A8EF:

		if (local40 == 0)
            goto INSN_18479A9EC
        endif

		INSN_18479A8F7:
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity
		ulong local43 = 0

		.SetComponentData<ProjectM.Audio.StudioEvent>()
		Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity
		  = .
		  = .
		  = .

		.SetComponentData<Unity.Transforms.LocalToWorld>()

		INSN_18479A9EC:

		if (soundOutput.SoundParameterCount <= 0)
            goto INSN_18479AB23
        endif
		System.Int32 soundParameterStartIndex = soundOutput.SoundParameterStartIndex
		soundParameterStartIndex += local43

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .

		if (lastFrameOutputIndex == -1)
            goto INSN_18479AA9E
        endif
		System.Int32 soundParameterStartIndex2 = elementAsRef.SoundParameterStartIndex
		soundParameterStartIndex2 += local43

		T item3 = .Item
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean2 = .Equals()

		if (boolean2 != False)
            goto INSN_18479AB0C
        endif

		INSN_18479AA9E:

		Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> buffer = .GetBuffer<ProjectM.Audio.StudioEventParameterBuffer>()

		System.Int32 int32 = .Add()

		INSN_18479AB0C:
		local43 += 1

		INSN_18479AB23:

		INSN_18479AB2A:

		.set_Item(local5, entity) //(Int32 index, T value)
		local5 += 1

		System.Int32 length4 = thisFrame.Length
		System.Int64 local54 = 0

		INSN_18479ABA9:

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_18479AC41
        endif

		Unity.Entities.Entity item4 = .Item

		[instruction error - managed method being called is null]

		if (item4 == 0)
            goto INSN_18479AC2B
        endif

		System.Boolean boolean3 = item4.HasComponent<ProjectM.Audio.StudioEvent>(item4) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18479AC2B
        endif

		item4.DestroyEntity(item4) //(Entity entity)

		INSN_18479AC2B:
		local54 += 1

		System.Int32 length6 = .Length

		INSN_18479AC41:
		Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput> parameters = thisFrame.Parameters
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = thisFrame.Entities

		elementAsRef.CopyFrom()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateVoiceEvents(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.VoiceData thisFrame, ProjectM.Sequencer.VoiceData lastFrame)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		Stunlock.Fmod.StudioManager StudioManager = orCreateSystem.<StudioManager>k__BackingField

		Unity.Entities.World world = StudioManager.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()

		System.Int32 length = thisFrame.Length

		if (length > 0)

		    .Add()
		    local4 += 1

		    System.Int32 length2 = thisFrame.Length
		endif
        

		System.Int32 length3 = thisFrame.Length

		if (length3 <= 0)
            goto INSN_18479B34C
        endif

		ProjectM.Sequencer.VoiceEventOutput voiceEventOutput = thisFrame.ElementAt(local4) //(Int32 index)
		System.Int32 lastFrameOutputIndex = voiceEventOutput.LastFrameOutputIndex

		if (lastFrameOutputIndex == -1)
            goto INSN_18479B05D
        endif
		local4 += 16

		T item = thisFrame.Item

		T item2 = thisFrame.Item
		ulong local23 = 0

		local4.set_Item()

		INSN_18479B05D:
		  = local23.

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		if (boolean == False)
            goto INSN_18479B326
        endif

		ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry

		System.Boolean boolean2 = existingSystem.TryGet<ProjectM.VoiceData>(local4, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean2 == False)
            goto INSN_18479B326
        endif
		  = local4.

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CurrentGender>()

		if (boolean3 == False)
            goto INSN_18479B104
        endif

		if ( != 1)
            goto INSN_18479B104
        endif
		  = local4.

		INSN_18479B104:
		ProjectM.PrefabGUID voiceType = voiceEventOutput.VoiceType
		System.Int32 local33 = voiceType.GuidHash

		System.Boolean boolean4 = ProjectM.Sequencer.VoiceEventBuilder.TryGetEventFromVoiceMapping()

		if (boolean4 == False)
            goto INSN_18479B326
        endif

		System.Guid guid = Stunlock.Fmod.FmodEventGuid.ToSystemGuid()

		System.Boolean boolean5 = local33.TryCreateInstance()

		if (boolean5 == False)
            goto INSN_18479B272
        endif

		if ( != local4)
            goto INSN_18479B1AF
        endif
		local4 += 3

		INSN_18479B1AF:
		System.Int64 local41 = 1
		  = voiceEventOutput.

		[instruction error - managed method being called is null]
		  = local3.

		FMOD.ATTRIBUTES_3D aTTRIBUTES_3D = Stunlock.Fmod.RuntimeUtils.To3DAttributes()

		FMOD.RESULT rESULT = .set3DAttributes()
		FMOD.Studio.EVENT_CALLBACK _ProgrammerSoundCallback = ProjectM.Sequencer.VoiceEventBuilder._ProgrammerSoundCallback

		FMOD.RESULT rESULT2 = .setCallback()

		FMOD.RESULT rESULT3 = .start()

		INSN_18479B272:
		ulong local55 = 0

		System.Boolean isValid = .isValid()

		if (isValid == False)
            goto INSN_18479B2F7
        endif
		  = voiceEventOutput.

		[instruction error - managed method being called is null]
		  = isValid.

		FMOD.ATTRIBUTES_3D aTTRIBUTES_3D2 = Stunlock.Fmod.RuntimeUtils.To3DAttributes()
		System.Single single = aTTRIBUTES_3D2.forward.z

		FMOD.RESULT rESULT4 = .set3DAttributes(local55) //(ATTRIBUTES_3D attributes)

		INSN_18479B2F7:

		.set_Item()

		INSN_18479B326:
		local4 += 1

		System.Int32 length4 = thisFrame.Length

		INSN_18479B34C:

		System.Int32 length5 = thisFrame.Length

		if (length5 <= 0)
            goto INSN_18479B430
        endif

		T item3 = thisFrame.Item
		ulong local67 = 0

		System.Boolean isValid2 = .isValid()

		if (isValid2 == False)
            goto INSN_18479B416
        endif

		T item4 = .Item

		if (constant83 == 0)
            goto INSN_18479B3EC
        endif

		if (constant83 == 0)
            goto INSN_18479B3E8
        endif

		if (constant83 != 1)
            goto INSN_18479B3FE
        endif

		FMOD.RESULT rESULT5 = .triggerCue()

		INSN_18479B3E8:

		INSN_18479B3EC:

		FMOD.RESULT rESULT6 = .stop()

		INSN_18479B3FE:

		FMOD.RESULT rESULT7 = .release()

		.clearHandle()

		INSN_18479B416:
		local4 += 1

		System.Int32 length6 = .Length

		INSN_18479B430:

		local41.CopyFrom()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateParticles(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.ParticleData thisFrame, ProjectM.Sequencer.ParticleData lastFrame, Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference> particlePrefabsToWarmup, Unity.Entities.Entity _ParticlePrefab)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		Unity.Entities.World local8 = .World

		ProjectM.Sequencer.ParticleLifetimeSystem local9 = local8.GetExistingSystem<ProjectM.Sequencer.ParticleLifetimeSystem>()
		System.Collections.Generic.List`1<UnityEngine.GameObject> local10 = local9._WarmupPrefabs

		System.Int32 local11 = particlePrefabsToWarmup.Length

		if (local11 > 0)

		    Stunlock.Sequencer.SequenceAssetReference local12 = particlePrefabsToWarmup.Item
		    System.Int32 local13 = local12.AssetIndex
		    System.Int32 local14 = local12.AssetIndex

		    Stunlock.Sequencer.SequenceAssetReferences local15 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<Stunlock.Sequencer.SequenceAssetReferences>()
		    System.Collections.Generic.List`1<UnityEngine.Object> local16 = local15.Objects
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] local18 = local16._items
		    T local19 = local18[local13]

		    if (local19 != 0)

		        if (local19 == 0)
                    goto INSN_18479A0DE
                endif
		    endif
            

		    local10.Add(local6) //(T item)
		    local6 += 1

		    System.Int32 local20 = particlePrefabsToWarmup.Length
		endif
        

		System.Int32 local21 = thisFrame.Length

		if (local21 <= 0)
            goto INSN_184799961
        endif
		ulong local22 = 0

		.Add(local22) //(T& value)
		local6 += 1

		System.Int32 local23 = thisFrame.Length

		INSN_184799961:

		Unity.Collections.NativeArray`1<T> local24 = thisFrame.AsArray()

		Unity.Collections.NativeArray`1<T> local25 = thisFrame.AsArray()

		Unity.Collections.NativeArray`1<ProjectM.Sequencer.VisualEffectParameterElement> local26 = thisFrame.Reinterpret<ProjectM.Sequencer.VisualEffectParameterElement>()

		System.Int32 local27 = thisFrame.Length

		if (local27 <= 0)
            goto INSN_184799F77
        endif

		ProjectM.Sequencer.ParticleOutput local28 = thisFrame.ElementAt(local6) //(Int32 index)
		System.Int32 local29 = local28.LastFrameOutputIndex

		if (local29 == -1)
            goto INSN_184799A39
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void UpdateAdditionalMaterials(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.AdditionalMaterialData thisFrame, ProjectM.Sequencer.AdditionalMaterialData lastFrame, Unity.Collections.NativeReference`1<System.Int32> entityAssociationIdCounter)
		ulong local5 = 0

		Unity.Entities.World world = .World

		ProjectM.Sequencer.AdditionalMaterialSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.AdditionalMaterialSystem>()

		Unity.Entities.World world2 = world.World

		ProjectM.Sequencer.SequencerEntityAssociationSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Sequencer.SequencerEntityAssociationSystem>()

		System.Int32 length = thisFrame.Length

		if (length > 0)

		    .Add()
		    local5 += 1

		    System.Int32 length2 = thisFrame.Length
		endif
        

		System.Int32 length3 = thisFrame.Length

		if (length3 <= 0)
            goto INSN_184798AC7
        endif

		ProjectM.Sequencer.AdditionalMaterialOutput additionalMaterialOutput = thisFrame.ElementAt(local5) //(Int32 index)
		System.Int32 lastFrameOutputIndex = additionalMaterialOutput.LastFrameOutputIndex

		if (lastFrameOutputIndex == -1)
            goto INSN_1847989E2
        endif

		Unity.Entities.Entity item = .Item
		System.Int32 lastFrameOutputIndex2 = additionalMaterialOutput.LastFrameOutputIndex
		ulong local21 = 0

		.set_Item(lastFrameOutputIndex2, local21) //(Int32 index, T value)

		INSN_1847989E2:
		ulong local22 = 0

		Unity.Entities.Entity entity = ProjectM.Sequencer.SequencerEntityAssociationSystem.CreateFakeEntity()

		if (additionalMaterialOutput.OutputParameter == 0xFFFFFFFFFFFFFFFF)
            goto INSN_184798A45
        endif

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer = .GetBuffer<Stunlock.Sequencer.BlackboardElement>(local22) //(Entity entity)

		..ctor(local22) //(DynamicBuffer`1 blackboardBuffer)

		.Write<Unity.Entities.Entity>(local22, entity) //(Blackboard blackboard, T value)

		INSN_184798A45:

		.Add(local22) //(T& value)

		.set_Item(local5, entity) //(Int32 index, T value)
		local5 += 1

		System.Int32 length4 = thisFrame.Length

		INSN_184798AC7:
		ulong local35 = 0
		System.Int32 16 = 16

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_184798B44
        endif
		System.Int32 16 = 16

		Unity.Entities.Entity item2 = .Item

		[instruction error - managed method being called is null]

		if (item2 == 0)
            goto INSN_184798B2E
        endif

		existingSystem2.RemoveEntity(item2) //(Entity entity)

		INSN_184798B2E:
		System.Int32 16 = 16
		local35 += 1

		System.Int32 length6 = .Length

		INSN_184798B44:

		local5.CopyFrom()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.UpdatePresentationPostGraphSystem.<>GetEntityQuery_ForCanOutputEntity_From()
		this.<>CanOutputEntity_entityQuery = constant15
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant25 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CanOutputEntity", {'constant25' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CanOutputEntity_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Sequencer.UpdatePresentationPostGraphSystem.<>GetEntityQuery_ForTheRest_From()
		this.<>TheRest_entityQuery = constant27
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TheRest", {'constant37' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TheRest_profilerMarker = intPtr2
		System.Int64 local24 = 1
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local25[0] = componentType

		[instruction error - managed method being called is null]
		System.Int64 local28 = 1
		this._SingletonEntityQuery_HybridCameraData_44 = constant43
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local29[0] = componentType2

		[instruction error - managed method being called is null]
		System.Int64 local32 = 1
		this._SingletonEntityQuery_LocalCharacter_45 = constant49
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraTarget>()
		local33[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_CameraTarget_46 = constant56
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCanOutputEntity_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.SequenceInstance>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.BlackboardElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTheRest_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.SequenceInstance>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.BlackboardElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void Initialize$<>c__DisplayClass_CanOutputEntity_RunWithoutJobSystem_00002307$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem
	static System.Void Initialize$<>c__DisplayClass_TheRest_RunWithoutJobSystem_00002310$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


