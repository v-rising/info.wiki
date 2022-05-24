Type: ColliderComponent


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	UnityEngine.Vector3 get_Center()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	System.Void set_Center(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.center.z = single

		base.ReserveDataUpdate()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	System.Void OnInit()

		base..ctor()

		if (this.isGlobal != False)
		    ulong local2 = 0

		    MagicaCloth.ChunkData chunkData = .CreateColliderParticleReal()

		    System.Boolean isValid = .IsValid()

		    if (isValid != False)
		        MagicaCloth.RuntimeStatus status = this.status

		        System.Boolean isActive = status.IsActive

		        if (isActive != False)
		            ulong local12 = 0

		            base.EnableTeamParticle(local12) //(Int32 teamId)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	System.Void OnDispose()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<System.Int32> list = new System.Collections.Generic.List`1<System.Int32>()

		list..ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict

		System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,MagicaCloth.ChunkData> keys = particleDict.Keys

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    list.Add(local2) //(T item)
		endif
        
		local3 += 1
		ulong local11 = 0

		.Dispose()

		if (local3 != 0)
            goto INSN_181FA09E3
        endif

		if (local3 == 0)
            goto INSN_181FA0824
        endif
		System.Int32 -1 = 4294967295

		INSN_181FA0824:

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_181FA097F
        endif

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance == False)
            goto INSN_181FA0854
        endif
		throw new System.NullReferenceException()

		if (local16 == 0)
            goto INSN_181FA0854
        endif

		TValue item = .Item

		while (local11 < local3)
		    local18 += local11

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    MagicaCloth.PhysicsManagerTeamData team = instance.Team

		    team.RemoveCollider()
		    local11 += 1
		endwhile
        

		.RemoveTeamParticle(local2) //(Int32 teamId)

		INSN_181FA097F:

		.Dispose()

		if (local3 != 0)
            goto INSN_181FA0A03
        endif

		.OnDispose()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181FA09E3:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181FA0A03:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	System.Int32 GetDataHash()
		System.Boolean isGlobal = this.isGlobal

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash(isGlobal) //(Object data)
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	UnityEngine.Vector3 CalcLocalPos(UnityEngine.Vector3 pos)

		UnityEngine.Transform transform = pos.transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Transform transform2 = pos.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		this. = single2
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	UnityEngine.Vector3 CalcLocalDir(UnityEngine.Vector3 dir)
		ulong local2 = 0

		UnityEngine.Transform transform = dir.transform

		UnityEngine.Vector3 vector3 = .InverseTransformDirection()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	MagicaCloth.ChunkData CreateColliderParticle(System.Int32 teamId)
		ulong local2 = 0

		System.Decimal decimal = .System.IConvertible.ToDecimal()

		System.Boolean isValid = .IsValid()

		if (isValid != False)
		      = teamId.

		    System.Boolean isActive = .IsActive

		    if (isActive != False)

		        teamId.EnableTeamParticle()
		    endif
            
		    this. = local5
		    return this
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	System.Void RemoveColliderParticle(System.Int32 teamId)

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict = this.particleDict
		    throw new System.NullReferenceException()

		    if (local4 != 0)
		        System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData> particleDict2 = this.particleDict

		        TValue item = .Item
		        ulong local7 = 0

		        if (item > 0)

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerTeamData team = instance.Team

		            team.RemoveCollider(teamId, teamId) //(Int32 teamId, Int32 particleIndex)
		            local7 += 1
		        endif
                

		        base.RemoveTeamParticle(teamId) //(Int32 teamId)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ColliderComponent
	System.Void .ctor()

		base..ctor()
		return


