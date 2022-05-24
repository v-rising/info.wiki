Type: BoneClothTarget


	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Int32 GetDataHash()
		System.Collections.Generic.List`1<UnityEngine.Transform> rootList = this.rootList

		System.Int32 dataHash = MagicaCloth.DataHashExtensions.GetDataHash<UnityEngine.Transform>(rootList) //(List`1 data)
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Int32 get_RootCount()
		System.Collections.Generic.List`1<UnityEngine.Transform> rootList = this.rootList
		System.Int32 _size = rootList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	UnityEngine.Transform GetRoot(System.Int32 index)
		System.Collections.Generic.List`1<UnityEngine.Transform> rootList = this.rootList
		System.Int32 _size = rootList._size
		ulong local4 = 0
		return local4
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Int32 GetRootIndex(UnityEngine.Transform root)
		System.Collections.Generic.List`1<UnityEngine.Transform> rootList = this.rootList

		System.Int32 int32 = rootList.IndexOf(root) //(T item)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)
		System.Collections.Generic.List`1<UnityEngine.Transform> rootList = this.rootList
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = rootList._items
		     local7 = _items[]

		    UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone()

		    rootList.set_Item(local3, replaceBone) //(Int32 index, T value)
		    System.Collections.Generic.List`1<UnityEngine.Transform> rootList2 = this.rootList
		    local3 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Void AddParentTransform()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.Transform> rootList = this.rootList

		if ( > local3)
		    System.Collections.Generic.HashSet`1<UnityEngine.Transform> hashSet = new System.Collections.Generic.HashSet`1<UnityEngine.Transform>()

		    hashSet..ctor()
		    System.Collections.Generic.List`1<UnityEngine.Transform> rootList2 = this.rootList

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Boolean boolean2 = UnityEngine.Object.op_Implicit(local2) //(Object exists)

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean3 = UnityEngine.Object.op_Implicit()

		            if (boolean3 != False)

		                [instruction error - managed method being called is null]

		                System.Boolean boolean4 = hashSet.Add()
		            endif
                    
		            local3 += 1
		            ulong local18 = 0

		            .Dispose()

		            if (constant45 != 0)
                        goto INSN_182095AC8
                    endif

		            if (local3 == 0)
                        goto INSN_18209596F
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_18209596F:
		            System.Int32 _count = hashSet._count
		            System.Int32[] local20 = new System.Int32[_count]

		            System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean5 = .MoveNext()

		            if (boolean5 == False)
                        goto INSN_182095A7E
                    endif

		            System.Boolean boolean6 = UnityEngine.Object.op_Implicit(local2) //(Object exists)

		            if (boolean6 == False)
                        goto INSN_182095A5F
                    endif

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerBoneData bone = instance.Bone
		            ulong local29 = 0

		            System.Int32 int32 = bone.AddBone(local2, -1, local29) //(Transform target, Int32 pindex, Boolean addParent)

		            INSN_182095A5F:
		            int32. = int32
		            local18 += 1

		            INSN_182095A7E:

		            .Dispose()

		            if (constant71 != 0)
                        goto INSN_182095AF2
                    endif
		        endif
                
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182095AC8:
		        throw new System.IndexOutOfRangeException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182095AF2:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Void RemoveParentTransform()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)
		    System.Int32[] parentIndexList = this.parentIndexList

		    if (parentIndexList != 0)

		        if (parentIndexList.Length != 0)
		            ulong local3 = 0
		            ulong local4 = 0

		            while (local4 < parentIndexList.Length)
		                System.Int32 int32 = parentIndexList[local3]

		                MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		                MagicaCloth.PhysicsManagerBoneData bone = instance.Bone
		                System.Int32 -1 = 4294967295

		                System.Boolean boolean = bone.RemoveBone(int32, -1) //(Int32 boneIndex, Int32 pindex)
		                System.Int32[] parentIndexList2 = this.parentIndexList
		                local3 += 1
		                local4 = local3
		            endwhile
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Void ResetFuturePredictionParentTransform()
		System.Int32[] parentIndexList = this.parentIndexList

		if (parentIndexList != 0)

		    if (parentIndexList.Length != 0)
		        ulong local2 = 0

		        while (local2 < parentIndexList.Length)
		            System.Int32 int32 = parentIndexList[local2]

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerBoneData bone = instance.Bone

		            bone.ResetFuturePrediction(int32) //(Int32 boneIndex)
		            System.Int32[] parentIndexList2 = this.parentIndexList
		            local2 += 1
		        endwhile
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Void ChangeUnityPhysicsCount(System.Boolean sw)
		System.Int32[] parentIndexList = this.parentIndexList

		if (parentIndexList != 0)

		    if (parentIndexList.Length != 0)
		        ulong local3 = 0

		        while (local3 < parentIndexList.Length)
		            System.Int32 int32 = parentIndexList[local3]

		            MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		            MagicaCloth.PhysicsManagerBoneData bone = instance.Bone

		            bone.ChangeUnityPhysicsCount(int32, sw) //(Int32 boneIndex, Boolean sw)
		            System.Int32[] parentIndexList2 = this.parentIndexList
		            local3 += 1
		        endwhile
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	MagicaCloth.BoneClothTarget/ConnectionMode get_Connection()
		MagicaCloth.BoneClothTarget/ConnectionMode connection = this.connection
		return connection



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Single get_SameSurfaceAngle()
		System.Single sameSurfaceAngle = this.sameSurfaceAngle
		return sameSurfaceAngle



	Generated Pseudocode:

	Declaring Type: MagicaCloth.BoneClothTarget
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor()
		this.rootList = list
		this.sameSurfaceAngle = 80

		base..ctor()
		return


