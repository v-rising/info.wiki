Type: MagicaCapsuleCollider


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	MagicaCloth.ComponentType GetComponentType()
		return 101



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void OnValidate()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)

		    MagicaCloth.Define/Error error = base.VerifyData()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void DataUpdate()
		ulong local2 = 0
		ulong local3 = 0

		this.Dispose()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,MagicaCloth.ChunkData> values = particleDict.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		TValue currentValue = enumerator.currentValue

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    while (local3 < constant20)
		        currentValue += local3
		        System.Single length = this.length
		        System.Single startRadius = this.startRadius
		        System.Single endRadius = this.endRadius

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerParticleData particle = instance.Particle

		        particle.SetRadius()

		        MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerParticleData particle2 = instance2.Particle
		        System.Single single = this.center.z

		        particle2.SetLocalPos()

		        MagicaCloth.MagicaPhysicsManager instance3 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerParticleData particle3 = instance3.Particle
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList = particle3.flagList

		        MagicaCloth.PhysicsManagerParticleData/ParticleFlag item = flagList.Item
		        System.Int32 64 = 64

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.UInt32 capsuleFlag = this.GetCapsuleFlag()

		        [instruction error - managed method being called is null]

		        MagicaCloth.MagicaPhysicsManager instance4 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerParticleData particle4 = instance4.Particle
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag> flagList2 = particle4.flagList

		        flagList2.set_Item()
		        local3 += 1
		    endwhile
            
		    goto INSN_183B210F2
            

		    .Dispose()

		    if (local44 != 0)
                goto INSN_183B2136D
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183B2136D:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Int32 GetDataHash()
		System.Boolean isGlobal = this.isGlobal

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(isGlobal) //(Object data)
		MagicaCloth.MagicaCapsuleCollider/Axis axis = this.axis

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash) //(Object data)
		System.Single length = this.length

		System.Int32 dataHash3 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash2) //(Object data)
		System.Single startRadius = this.startRadius

		System.Int32 dataHash4 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash3) //(Object data)
		System.Single endRadius = this.endRadius

		System.Int32 dataHash5 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash4) //(Object data)
		dataHash5 += dataHash4
		dataHash5 += dataHash3
		dataHash5 += dataHash2
		dataHash5 += dataHash
		return dataHash5



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	MagicaCloth.MagicaCapsuleCollider/Axis get_AxisMode()
		MagicaCloth.MagicaCapsuleCollider/Axis axis = this.axis
		return axis



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void set_AxisMode(MagicaCloth.MagicaCapsuleCollider/Axis value)
		this.axis = value

		base.ReserveDataUpdate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Single get_Length()
		System.Single length = this.length
		return length



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void set_Length(System.Single value)
		this.length = value

		base.ReserveDataUpdate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Single get_StartRadius()
		System.Single startRadius = this.startRadius
		return startRadius



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void set_StartRadius(System.Single value)
		this.startRadius = value

		base.ReserveDataUpdate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Single get_EndRadius()
		System.Single endRadius = this.endRadius
		return endRadius



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void set_EndRadius(System.Single value)
		this.endRadius = value

		base.ReserveDataUpdate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	MagicaCloth.ChunkData CreateColliderParticleReal(System.Int32 teamId)
		ulong local2 = 0
		  = teamId.

		if (local2 != 0)
		else
		endif
        
		  = teamId.
		  = teamId.
		  = teamId.
		  = teamId.

		[instruction error - managed method being called is null]
		  = local2.
		ulong local7 = 0

		MagicaCloth.ChunkData chunkData = .CreateParticle()

		System.Boolean isValid = .IsValid()

		if (isValid == False)
            goto INSN_183B20FA3
        endif

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		MagicaCloth.PhysicsManagerTeamData team = instance.Team

		team.AddCollider()

		INSN_183B20FA3:
		this. = local11
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.UInt32 GetCapsuleFlag()
		MagicaCloth.MagicaCapsuleCollider/Axis axis = this.axis

		if (axis != 0)
		    return 256
		endif
        
		return 64



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	UnityEngine.Vector3 GetLocalDir()

		if ( != 0)

		    if ( != 1)

		        UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    else

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    else

		        UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    endif
            
		    System.Single single = right.z
		    this. = single
		    return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	UnityEngine.Vector3 GetLocalUp()

		if ( != 0)

		    if ( == 1)

		        UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    else

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    endif
            
		    System.Single single = up.z
		    this. = single
		    return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Single GetScale()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 lossyScale = .lossyScale
		System.Single single = lossyScale.z
		MagicaCloth.MagicaCapsuleCollider/Axis axis = this.axis

		if (axis != 0)

		    if (axis != 1)
		        return single
		    endif
            
		    return constant5
		endif
        
		return constant6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Boolean CalcNearPoint(UnityEngine.Vector3 pos, UnityEngine.Vector3& p, UnityEngine.Vector3& dir, UnityEngine.Vector3& d, System.Boolean skinning)
		ulong local7 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		dir.z = single
		MagicaCloth.MagicaCapsuleCollider/Axis axis = this.axis

		if (axis != 0)

		    if (axis != 1)

		        UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		    else

		        UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    else

		        UnityEngine.Vector3 right = UnityEngine.Vector3.right
		    endif
            
		    System.Single single2 = right.z

		    UnityEngine.Transform transform = base.transform
		    System.Single single3 = this.center.z

		    UnityEngine.Vector3 vector3 = .TransformPoint()
		    System.Single single4 = vector3.z

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Quaternion rotation = this.rotation

		    UnityEngine.Transform transform3 = base.transform

		    UnityEngine.Vector3 lossyScale = .lossyScale
		    System.Single single5 = lossyScale.z
		    MagicaCloth.MagicaCapsuleCollider/Axis axis2 = this.axis

		    if (axis2 == 0)
                goto INSN_183B20788
            endif

		    if (axis2 == 1)
                goto INSN_183B2077F
            endif

		    INSN_183B2077F:

		    INSN_183B20788:
		    ulong local33 = 0

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single6 = vector32.z

		    UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single7 = vector33.z

		    if ( != 0)
                goto INSN_183B20AAB
            endif

		    UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single8 = vector34.z
		    single2 = single4

		    UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		    System.Single single9 = vector35.z

		    INSN_183B20AAB:
		    System.Single single10 = pos.z

		    [instruction error - managed method being called is null]
		      = single10.

		    [instruction error - managed method being called is null]
		      = single10.

		    [instruction error - managed method being called is null]
		      = single10.

		    [instruction error - managed method being called is null]

		    if (single10 != 0)
                goto INSN_183B20BDC
            endif

		    INSN_183B20BDC:

		    System.Boolean isNaN = System.Single.IsNaN(0x3F800000) //(Single f)
		    ulong local56 = 0

		    if (isNaN != False)
                goto INSN_183B20BF8
            endif

		    if (local56 <= 0x3F800000)
                goto INSN_183B20BFC
            endif

		    INSN_183B20BF8:
		    ulong local57 = 0

		    INSN_183B20BFC:

		    if ( != 0)
                goto INSN_183B20CAA
            endif

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single11 = zero2.z
		    p.z = single11

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		    System.Single single12 = zero3.z
		    ulong local64 = 0
		    single11. = single12
		    return local64

		    INSN_183B20CAA:
		    System.Single startRadius = this.startRadius
		    System.Single endRadius = this.endRadius

		    System.Single single13 = UnityEngine.Mathf.Lerp(startRadius, endRadius, local57) //(Single a, Single b, Single t)
		    this. = single4
		    System.Single single14 = pos.z

		    System.Single magnitude = .magnitude
		    endRadius = magnitude

		    if (single13 > endRadius)
                goto INSN_183B20E09
            endif

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single15 = normalized.z
		    dir.z = single15
		    magnitude = endRadius
		      = this.
		    p.z = single15

		    INSN_183B20E09:
		    System.Single single16 = pos.z
		    p.z = single16

		    if (single15 <= constant53)
                goto INSN_183B20E3D
            endif

		    UnityEngine.Vector3 normalized2 = single15.normalized
		    System.Single single17 = normalized2.z
		    dir.z = single17

		    INSN_183B20E3D:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaCapsuleCollider
	System.Void .ctor()
		this.length = 0.2
		this.startRadius = 0.1
		this.endRadius = 0.1

		base..ctor()
		return


