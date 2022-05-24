Type: MagicaPlaneCollider


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPlaneCollider
	MagicaCloth.ComponentType GetComponentType()
		return 102



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPlaneCollider
	System.Void OnValidate()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying != False)

		    MagicaCloth.Define/Error error = base.VerifyData()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPlaneCollider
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
		        System.Single single = this.center.z
		        currentValue += local2

		        particle2.SetLocalPos()
		        local2 += 1
		    endwhile
            
		    goto INSN_183D3CDF0
            

		    .Dispose()

		    if (local15 != 0)
                goto INSN_183D3CEEC
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183D3CEEC:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPlaneCollider
	MagicaCloth.ChunkData CreateColliderParticleReal(System.Int32 teamId)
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

	Declaring Type: MagicaCloth.MagicaPlaneCollider
	System.Boolean CalcNearPoint(UnityEngine.Vector3 pos, UnityEngine.Vector3& p, UnityEngine.Vector3& dir, UnityEngine.Vector3& d, System.Boolean skinning)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		dir.z = single

		UnityEngine.Transform transform = base.transform
		System.Single single2 = this.center.z

		UnityEngine.Vector3 vector3 = single2.TransformPoint()

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 up = this.up
		System.Single single3 = pos.z

		UnityEngine.Vector3 vector32 = UnityEngine.Vector3.Project()
		System.Single single4 = vector32.z
		System.Single single5 = pos.z
		p.z = single4
		single5. = single4

		UnityEngine.Vector3 normalized = single4.normalized
		System.Single single6 = normalized.z
		dir.z = single6
		  =  * .
		  =  * .
		ulong local31 = 0
		return normalized
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaPlaneCollider
	System.Void .ctor()

		base..ctor()
		return


