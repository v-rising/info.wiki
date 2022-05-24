Type: PhysicsTeamData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Int32 GetDataHash()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash<MagicaCloth.ColliderComponent>(colliderList) //(List`1 data)
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Void Init(System.Int32 teamId)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		    if (boolean2 != False)

		        MagicaCloth.ChunkData chunkData = .CreateColliderParticle(local3) //(Int32 teamId)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_181A7CFF2
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_181A7CFF2:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Void Dispose(System.Int32 teamId)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Boolean boolean2 = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		        if (boolean2 != False)

		            local3.RemoveColliderParticle(teamId) //(Int32 teamId)
		        endif
                
		        local4 += 1

		        .Dispose()

		        if (constant28 != 0)
                    goto INSN_181A7CE2D
                endif

		        if (local4 == 0)
                    goto INSN_181A7CD3C
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181A7CD3C:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_181A7CDCA
                endif

		        System.Boolean boolean4 = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		        if (boolean4 == False)
                    goto INSN_181A7CD70
                endif

		        local3.RemoveColliderParticle()

		        INSN_181A7CDCA:

		        .Dispose()

		        if (constant50 != 0)
                    goto INSN_181A7CE3E
                endif

		        .Clear()
		    endif
            
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181A7CE2D:
		    throw new System.NullReferenceException()

		    INSN_181A7CE3E:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Void AddCollider(MagicaCloth.ColliderComponent collider)

		System.Boolean boolean = UnityEngine.Object.op_Implicit(collider) //(Object exists)

		if (boolean != False)
		    System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> addColliderList = this.addColliderList

		    System.Boolean boolean2 = addColliderList.Contains(collider) //(T item)

		    if (boolean2 == False)
		        System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> addColliderList2 = this.addColliderList

		        addColliderList2.Add(collider) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Void RemoveCollider(MagicaCloth.ColliderComponent collider)

		System.Boolean boolean = UnityEngine.Object.op_Implicit(collider) //(Object exists)

		if (boolean != False)
		    System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> addColliderList = this.addColliderList

		    System.Boolean boolean2 = addColliderList.Contains(collider) //(T item)

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> addColliderList2 = this.addColliderList

		        System.Boolean boolean3 = addColliderList2.Remove(collider) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Int32 get_ColliderCount()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList
		System.Int32 _size = colliderList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> get_ColliderList()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList
		return colliderList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> get_PenetrationIgnoreColliderList()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> penetrationIgnoreColliderList = this.penetrationIgnoreColliderList
		return penetrationIgnoreColliderList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Boolean get_MergeAvatarCollider()
		System.Boolean mergeAvatarCollider = this.mergeAvatarCollider
		return mergeAvatarCollider



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Void ValidateColliderList()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList

		System.Boolean boolean = MagicaCloth.ShareDataObject.RemoveNullAndDuplication<MagicaCloth.ColliderComponent>(colliderList) //(List`1 data)
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsTeamData
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list..ctor()
		this.colliderList = list
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list2 = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list2..ctor()
		this.penetrationIgnoreColliderList = list2
		this.mergeAvatarCollider = True
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list3 = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list3..ctor()
		this.addColliderList = list3

		base..ctor()
		return


