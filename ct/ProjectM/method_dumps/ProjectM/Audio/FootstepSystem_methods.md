Type: FootstepSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.FootstepSystem
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem

		Unity.Entities.World world = base.World

		ProjectM.Hybrid.HybridModelSystem existingSystem = world.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()
		this._HybridModelSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local10[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local10[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventParameterBuffer>()
		local10[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventDestroyOnCompletion>()
		local10[3] = componentType4

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local10) //(ComponentType[] types)
		this._Archetype = entityArchetype
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'FootstepEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local17[0] = componentType5

		[instruction error - managed method being called is null]
		this._Query = constant43
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.FootstepSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 108 = 108
		ulong local3 = 0
		ulong local4 = 0
		ulong local6 = 0
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		System.Boolean isInitialized = StudioManager.IsInitialized

		if (isInitialized != False)
		    ProjectM.Audio.StudioManagerSystem _StudioManagerSystem2 = this._StudioManagerSystem
		    Stunlock.Fmod.StudioManager StudioManager2 = _StudioManagerSystem2.<StudioManager>k__BackingField
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.FootstepEvent> nativeArray = .ToComponentDataArray<ProjectM.FootstepEvent>()

		    if (local4 < )
		        System.Int64 local16 = local4 * 28

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Mounter>()

		        if (boolean != False)

		            [instruction error - managed method being called is null]

		            if (boolean != False)
                        goto INSN_18226424B
                    endif
		        endif
                
		        ulong local21 = 0
		        ProjectM.Hybrid.HybridModelSystem _HybridModelSystem = this._HybridModelSystem
		        System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = _HybridModelSystem._EntityToGameObject

		        System.Boolean boolean2 = _EntityToGameObject.TryGetValue()

		        if (boolean2 == False)
                    goto INSN_182263AF0
                endif

		        System.Boolean boolean3 = local4.TryGetComponent<ProjectM.Hybrid.HybridModelFootstepComponent>(local4) //(T& component)

		        if (boolean3 == False)
                    goto INSN_182263AF0
                endif

		        if ( == 0)
                    goto INSN_182263AF0
                endif
		          = local4.
		          = local4.

		        if (constant54 == 0)
                    goto INSN_182263C25
                endif
		        System.Int32 0 = 0

		        Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()

		        ..ctor()

		        INSN_182263AF0:

		        if ( != 0)
                    goto INSN_182263B8B
                endif

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Footstep>()

		        if (boolean4 == False)
                    goto INSN_182263B7D
                endif

		        ..ctor(local3) //(T value)

		        INSN_182263B7D:

		        if ( == 0)
                    goto INSN_18226424B
                endif

		        INSN_182263B8B:

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Velocity>()

		        if (boolean5 == False)
                    goto INSN_182263BE8
                endif

		        System.Single single = Unity.Mathematics.math.length()

		        INSN_182263BE8:

		        T value = .Value
		          = .

		        if (value != 0)
                    goto INSN_182263C72
                endif
		        local4 += 1

		        INSN_182263C25:

		        UnityEngine.GameObject gameObject = value.gameObject

		        System.String string = System.String.Format("HybridModelFootstepComponent on {0} has OverrideCharFootstep but is missing footsteps.", gameObject) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        local4 += 1

		        INSN_182263C72:

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityBar_Client>()

		        if (boolean6 == False)
                    goto INSN_182263CB1
                endif

		        System.Boolean isCasting = .IsCasting()

		        if (isCasting != False)
                    goto INSN_18226424B
                endif

		        INSN_182263CB1:

		        T value2 = .Value
		          = .
		        ulong local55 = 0

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager
		        Unity.Entities.EntityArchetype _Archetype = this._Archetype

		        Unity.Entities.Entity entity = .CreateEntity(_Archetype) //(EntityArchetype archetype)

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager
		        Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		        Unity.Mathematics.float4 float4 = float4x4.c1
		        Unity.Mathematics.float4 float42 = float4x4.c2
		        Unity.Mathematics.float4 float43 = float4x4.c3

		        .SetComponentData<Unity.Transforms.LocalToWorld>()

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        .SetComponentData<ProjectM.Audio.StudioEvent>()

		        T value3 = .Value
		          = .

		        System.Guid guid = Stunlock.Fmod.FmodEventGuid.ToSystemGuid()

		        FMOD.Studio.EventDescription eventDescription = StudioManager2.GetEventDescription()

		        FMOD.RESULT parameterDescriptionByName = .getParameterDescriptionByName("footstep_surface", local6) //(String name, PARAMETER_DESCRIPTION& parameter)

		        if (parameterDescriptionByName != 0)
                    goto INSN_18226404A
                endif

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> buffer = .GetBuffer<ProjectM.Audio.StudioEventParameterBuffer>()

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		        System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		        System.Int32 int32 = .Add()

		        INSN_18226404A:

		        FMOD.RESULT parameterDescriptionByName2 = .getParameterDescriptionByName("isRunning", local6) //(String name, PARAMETER_DESCRIPTION& parameter)

		        if (parameterDescriptionByName2 != 0)
                    goto INSN_182264138
                endif

		        System.Single single2 = UnityEngine.Mathf.Clamp01(single) //(Single value)
		        single = single2

		        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> buffer2 = .GetBuffer<ProjectM.Audio.StudioEventParameterBuffer>()

		        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString642.
		        System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		        System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		        System.Int32 int322 = .Add()

		        INSN_182264138:

		        T value4 = .Value
		          = .

		        if (value4 == 0)
                    goto INSN_18226424B
                endif

		        FMOD.RESULT parameterDescriptionByName3 = .getParameterDescriptionByName("isNotMoving", local6) //(String name, PARAMETER_DESCRIPTION& parameter)

		        if (parameterDescriptionByName3 != 0)
                    goto INSN_18226424B
                endif

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> buffer3 = .GetBuffer<ProjectM.Audio.StudioEventParameterBuffer>()

		        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString643.
		        System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		        System.Byte byte00146 = fixedString643.bytes.offset0032.byte0014

		        System.Int32 int323 = .Add()

		        INSN_18226424B:
		        local4 += 1
		    endif
            

		    Unity.Entities.EntityManager entityManager11 = base.EntityManager
		    Unity.Entities.EntityQuery _Query = this._Query

		    .DestroyEntity(_Query) //(EntityQuery entityQuery)
		    throw new System.MissingMethodException()

		    if (local130 != 0)
                goto INSN_182264311
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182264311:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.FootstepSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.FootstepSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


