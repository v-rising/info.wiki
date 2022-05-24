Type: MagicaSphereCollider


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	MagicaCloth.ComponentType GetComponentType()
		return 100



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Void OnValidate()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)

		    MagicaCloth.Define/Error error = base.VerifyData()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Void DataUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		this.Dispose()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,MagicaCloth.ChunkData> values = particleDict.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		TValue currentValue = enumerator.currentValue

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    while (local2 < constant18)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		        MagicaCloth.PhysicsManagerParticleData particle = instance.particle
		        particle.manager = instance
		        MagicaCloth.PhysicsManagerParticleData particle2 = instance.particle
		        System.Single radius = this.radius
		        currentValue += local2

		        particle2.SetRadius()

		        MagicaCloth.MagicaPhysicsManager instance2 = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		        MagicaCloth.PhysicsManagerParticleData particle3 = instance2.particle
		        particle3.manager = instance2
		        MagicaCloth.PhysicsManagerParticleData particle4 = instance2.particle
		        System.Single single = this.center.z

		        particle4.SetLocalPos()
		        local2 += 1
		    endwhile
            
		    goto INSN_1821F45A0
            

		    .Dispose()

		    if (local20 != 0)
                goto INSN_1821F473C
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1821F473C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Single get_Radius()
		System.Single radius = this.radius
		return radius



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Void set_Radius(System.Single value)
		this.radius = value

		base.ReserveDataUpdate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Int32 GetDataHash()

		System.Int32 dataHash = base.GetDataHash()
		System.Single radius = this.radius

		System.Int32 dataHash2 = MagicaCloth.DataHashExtensions.GetDataHash(dataHash) //(Object data)
		dataHash2 += dataHash
		return dataHash2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	MagicaCloth.ChunkData CreateColliderParticleReal(System.Int32 teamId)
		  = teamId.
		ulong local2 = 0
		  = teamId.

		[instruction error - managed method being called is null]
		  = local2.
		ulong local8 = 0

		MagicaCloth.ChunkData chunkData = .CreateParticle()

		System.Boolean isValid = .IsValid()

		if (isValid != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		    MagicaCloth.PhysicsManagerTeamData team = instance.team
		    team.manager = instance
		    MagicaCloth.PhysicsManagerTeamData team2 = instance.team

		    team2.AddCollider()
		endif
        
		this. = local12
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Single GetScale()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 lossyScale = .lossyScale
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Boolean CalcNearPoint(UnityEngine.Vector3 pos, UnityEngine.Vector3& p, UnityEngine.Vector3& dir, UnityEngine.Vector3& d, System.Boolean skinning)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		dir.z = single

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 lossyScale = this.lossyScale

		UnityEngine.Transform transform2 = base.transform
		System.Single single2 = this.center.z

		UnityEngine.Vector3 vector3 = single2.TransformPoint()
		System.Single single3 = pos.y
		System.Single single4 = vector3.z

		System.Single magnitude = single4.magnitude
		single3 = magnitude
		System.Single local25 =  * this.radius

		if (local25 < single3)

		    UnityEngine.Vector3 normalized = single4.normalized
		    System.Single single5 = normalized.z
		    dir.z = single5
		    magnitude = local25
		    p.z = normalized
		else
		    System.Single single6 = pos.z
		    ulong local31 = 0
		    p.z = single6

		    if (single3 > local31)

		        UnityEngine.Vector3 normalized2 = single4.normalized
		        System.Single single7 = normalized2.z
		        dir.z = single7
		    endif
            
		    return True
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaSphereCollider
	System.Void .ctor()
		this.radius = 0.05

		base..ctor()
		return


