Type: ParticleComponent


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	MagicaCloth.RuntimeStatus get_Status()
		MagicaCloth.RuntimeStatus status = this.status
		return status



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Int32 get_CenterParticleIndex()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict
		throw new System.NullReferenceException()

		if (local3 == 0)
		    return -1
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict2 = this.particleDict

		TValue item = .Item
		return constant12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void Start()

		this.Init()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnEnable()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean boolean = status.SetEnable(True) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnDisable()
		MagicaCloth.RuntimeStatus status = this.status
		ulong local3 = 0

		System.Boolean boolean = status.SetEnable(local3) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnDestroy()

		this.OnDispose()
		MagicaCloth.RuntimeStatus status = this.status

		status.SetDispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void Init()
		MagicaCloth.RuntimeStatus status = this.status
		System.Action action = new System.Action()

		action..ctor(this, {'OnUpdateStatus' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status.UpdateStatusAction = action
		MagicaCloth.RuntimeStatus status2 = this.status
		System.Func`1<System.Object> func = new System.Func`1<System.Object>()

		func..ctor(this, {'<Init>b__11_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status2.OwnerFunc = func
		MagicaCloth.RuntimeStatus status3 = this.status

		if (status3.init == False)

		    if (status3.initStart == False)

		        status3.SetInitStart()

		        System.Boolean boolean = this.VerifyData()

		        if (boolean == False)
                    goto INSN_1836C6762
                endif

		        this.OnInit()
		        MagicaCloth.RuntimeStatus status4 = this.status

		        System.Boolean isInitError = status4.IsInitError

		        if (isInitError == False)
		            MagicaCloth.RuntimeStatus status5 = this.status

		            status5.SetInitComplete()
		            MagicaCloth.RuntimeStatus status6 = this.status

		            System.Boolean boolean2 = status6.UpdateStatus()
		        endif
                
		        return

		        INSN_1836C6762:

		        status3.SetInitError()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnUpdateStatus()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive == False)

		    System.Int32 dataHash = this.GetDataHash()
		    return
		endif
        

		System.Int32 dataHash2 = this.GetDataHash()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Boolean VerifyData()
		return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnInit()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnDispose()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    this.RemoveParticle()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnActive()

		this.EnableParticle()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void OnInactive()

		this.DisableParticle()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void EnableParticle()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,MagicaCloth.ChunkData> keys = particleDict.Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict2 = this.particleDict

		    TValue item = .Item

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		    System.Func`2<System.Int32,UnityEngine.Transform> func = new System.Func`2<System.Int32,UnityEngine.Transform>()

		    func..ctor(this, {'UserTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`2<System.Int32,Unity.Mathematics.float3> func2 = new System.Func`2<System.Int32,Unity.Mathematics.float3>()

		    func2..ctor(this, {'UserTransformLocalPosition' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    System.Func`2<System.Int32,Unity.Mathematics.quaternion> func3 = new System.Func`2<System.Int32,Unity.Mathematics.quaternion>()

		    func3..ctor(this, {'UserTransformLocalRotation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    particle.SetEnable()
		endif
        

		.Dispose()

		if (local17 != 0)
            goto INSN_1836C63DA
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1836C63DA:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void DisableParticle()
		ulong local2 = 0

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		    System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,MagicaCloth.ChunkData> keys = particleDict.Keys

		    System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        this.DisableTeamParticle(local2) //(Int32 teamId)
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_1836C5EEF
            endif
		endif
        
		return

		INSN_1836C5EEF:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void EnableTeamParticle(System.Int32 teamId)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		TValue item = .Item

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		System.Func`2<System.Int32,UnityEngine.Transform> func = new System.Func`2<System.Int32,UnityEngine.Transform>()

		func..ctor(this, {'UserTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.float3> func2 = new System.Func`2<System.Int32,Unity.Mathematics.float3>()

		func2..ctor(this, {'UserTransformLocalPosition' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.quaternion> func3 = new System.Func`2<System.Int32,Unity.Mathematics.quaternion>()

		func3..ctor(this, {'UserTransformLocalRotation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		particle.SetEnable()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void DisableTeamParticle(System.Int32 teamId)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		TValue item = .Item

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerParticleData particle = instance.Particle
		System.Func`2<System.Int32,UnityEngine.Transform> func = new System.Func`2<System.Int32,UnityEngine.Transform>()

		func..ctor(this, {'UserTransform' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.float3> func2 = new System.Func`2<System.Int32,Unity.Mathematics.float3>()

		func2..ctor(this, {'UserTransformLocalPosition' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Func`2<System.Int32,Unity.Mathematics.quaternion> func3 = new System.Func`2<System.Int32,Unity.Mathematics.quaternion>()

		func3..ctor(this, {'UserTransformLocalRotation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		particle.SetEnable()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void ReserveDataUpdate()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerComponent component = instance.Component
		    System.Collections.Generic.HashSet`1<MagicaCloth.ParticleComponent> dataUpdateParticleSet = component.dataUpdateParticleSet

		    System.Boolean boolean = dataUpdateParticleSet.Add(this) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void DataUpdate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	MagicaCloth.ChunkData CreateParticle(System.UInt32 flag, System.Int32 teamId, System.Single depth, Unity.Mathematics.float3 radius, Unity.Mathematics.float3 localPos)
		  = flag.
		throw new System.NullReferenceException()

		if (local6 == 0)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		    ulong local8 = 0

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team

		    System.Boolean isFlag = team.IsFlag(local8, 128) //(Int32 teamId, UInt32 flag)

		    if (isFlag != False)
		    endif
            

		    UnityEngine.Transform transform = flag.transform

		    MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerParticleData particle = instance2.Particle

		    UnityEngine.Vector3 position = instance2.position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]

		    UnityEngine.Quaternion rotation = single.rotation

		    [instruction error - managed method being called is null]

		    MagicaCloth.ChunkData chunkData = .CreateParticle()
		      = flag.

		    .Add(particle, teamId) //(TKey key, TValue value)

		    flag.DisableTeamParticle()
		    this. = constant27
		    return this
		endif
        
		this. = 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void RemoveTeamParticle(System.Int32 teamId)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    this.DisableTeamParticle(teamId) //(Int32 teamId)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		    TValue item = .Item

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerParticleData particle = instance.Particle

		    particle.RemoveParticle()
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict2 = this.particleDict

		    System.Boolean boolean = particleDict2.Remove(teamId) //(TKey key)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void RemoveParticle()
		. = 18446744073709551614
		ulong local1 = 0

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		    System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,MagicaCloth.ChunkData> keys = particleDict.Keys

		    System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Boolean isInstance2 = MagicaCloth.CreateSingleton`1.IsInstance()

		        if (isInstance2 != False)

		            this.DisableTeamParticle(local1) //(Int32 teamId)
		            System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict2 = this.particleDict

		            TValue item = .Item

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerParticleData particle = instance.Particle

		            particle.RemoveParticle()
		            System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict3 = this.particleDict

		            System.Boolean boolean2 = particleDict3.Remove(local1) //(TKey key)
		        endif
                

		        .Dispose()

		        if (local20 != 0)
                    goto INSN_1836C6B89
                endif
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict4 = this.particleDict

		    particleDict4.Clear()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1836C6B89:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	UnityEngine.Transform UserTransform(System.Int32 vindex)

		UnityEngine.Transform transform = base.transform
		return transform



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	Unity.Mathematics.float3 UserTransformLocalPosition(System.Int32 vindex)

		UnityEngine.Transform transform = vindex.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z

		[instruction error - managed method being called is null]
		  = single.
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	Unity.Mathematics.quaternion UserTransformLocalRotation(System.Int32 vindex)

		UnityEngine.Transform transform = vindex.transform

		UnityEngine.Quaternion localRotation = .localRotation

		[instruction error - managed method being called is null]
		this. = constant16
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData>()

		dictionary..ctor()
		this.particleDict = dictionary
		MagicaCloth.RuntimeStatus runtimeStatus = new MagicaCloth.RuntimeStatus()

		runtimeStatus..ctor()
		this.status = runtimeStatus

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ParticleComponent
	System.Object <Init>b__11_0()
		return this


