Type: MagicaAvatarRuntime


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void Create()

		this.CreateBoneDict()
		MagicaCloth.MagicaAvatar owner = this.owner

		MagicaCloth.ColliderComponent[] componentsInChildren = owner.GetComponentsInChildren<MagicaCloth.ColliderComponent>()

		if (componentsInChildren != 0)

		    if (componentsInChildren.Length != 0)
		        System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList

		        colliderList.AddRange(componentsInChildren) //(IEnumerable`1 collection)
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void Dispose()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void Active()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void Inactive()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Int32 get_AvatarPartsCount()
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = this.avatarPartsList
		System.Int32 _size = avatarPartsList._size
		return _size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	MagicaCloth.MagicaAvatarParts GetAvatarParts(System.Int32 index)
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = this.avatarPartsList
		ulong local3 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = avatarPartsList._items
		T t = _items[index]
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void CreateBoneDict()
		MagicaCloth.MagicaAvatar owner = this.owner

		UnityEngine.Transform[] componentsInChildren = owner.GetComponentsInChildren<UnityEngine.Transform>()
		ulong local3 = 0
		System.Int32 length = componentsInChildren.Length

		if (local3 < length)
		    System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict = this.boneDict
		    UnityEngine.Transform transform = componentsInChildren[local3]

		    System.String name = transform.name
		    throw new System.NullReferenceException()

		    if (local9 == 0)
		        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict2 = this.boneDict

		        System.String name2 = transform.name
		        throw new System.NullReferenceException()
		        System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> boneReferenceDict = this.boneReferenceDict
		        throw new System.NullReferenceException()
		        local3 += 1
		    endif
            

		    System.String errorMessage = MagicaCloth.Define.GetErrorMessage(0x4E20) //(Error err)

		    System.String name3 = transform.name

		    System.String string = System.String.Format("{0} [{1}]", errorMessage, name3) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void CreateColliderList()
		MagicaCloth.MagicaAvatar owner = this.owner

		MagicaCloth.ColliderComponent[] componentsInChildren = owner.GetComponentsInChildren<MagicaCloth.ColliderComponent>()

		if (componentsInChildren != 0)

		    if (componentsInChildren.Length != 0)
		        System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = this.colliderList

		        colliderList.AddRange(componentsInChildren) //(IEnumerable`1 collection)
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Int32 GetColliderCount()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)
		    MagicaCloth.MagicaAvatar owner = this.owner

		    MagicaCloth.ColliderComponent[] componentsInChildren = owner.GetComponentsInChildren<MagicaCloth.ColliderComponent>()
		    System.Int32 length = componentsInChildren.Length
		    return length
		endif
        
		endwhile
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Collections.Generic.List`1<UnityEngine.Transform> CheckOverlappingTransform()
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor()
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor()
		MagicaCloth.MagicaAvatar owner = this.owner

		UnityEngine.Transform[] componentsInChildren = owner.GetComponentsInChildren<UnityEngine.Transform>()
		MagicaCloth.MagicaAvatar owner2 = this.owner

		UnityEngine.Transform transform = owner2.transform
		ulong local8 = 0
		System.Int32 length = componentsInChildren.Length

		if (local8 < length)
		    UnityEngine.Transform transform2 = componentsInChildren[local8]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(transform2, transform) //(Object x, Object y)

		    if (boolean == False)

		        System.String name = transform2.name

		        System.Boolean boolean2 = hashSet.Contains(name) //(T item)

		        if (boolean2 == False)

		            System.String name2 = transform2.name

		            System.Boolean boolean3 = hashSet.Add(name2) //(T item)
		            local8 += 1
		        endif
                

		        list.Add(transform2) //(T item)
		    endif
            
		    local8 += 1
		endif
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Int32 AddAvatarParts(MagicaCloth.MagicaAvatarParts parts)
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(parts, local5) //(Object x, Object y)

		if (boolean == False)
		    MagicaCloth.MagicaAvatar parentAvatar = parts.parentAvatar
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parentAvatar, local9) //(Object x, Object y)

		    if (boolean2 == False)

		        UnityEngine.GameObject gameObject = parts.gameObject

		        System.Boolean activeSelf = gameObject.activeSelf

		        if (activeSelf == False)

		            UnityEngine.GameObject gameObject2 = parts.gameObject

		            gameObject2.SetActive(True) //(Boolean value)
		        endif
                
		        MagicaCloth.MagicaAvatar owner = this.owner

		        owner.Init()

		        UnityEngine.SkinnedMeshRenderer[] componentsInChildren = parts.GetComponentsInChildren<UnityEngine.SkinnedMeshRenderer>()

		        System.Collections.Generic.List`1<MagicaCloth.CoreComponent> magicaComponentList = parts.GetMagicaComponentList()
		        MagicaCloth.MagicaAvatar owner2 = this.owner

		        UnityEngine.Transform transform = owner2.transform

		        UnityEngine.Transform transform2 = parts.transform

		        UnityEngine.Transform transform3 = parts.transform
		        ulong local31 = 0

		        transform3.SetParent(transform, local31) //(Transform parent, Boolean worldPositionStays)

		        UnityEngine.Transform transform4 = parts.transform

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        System.Single single = zero.z

		        transform4.set_localPosition()

		        UnityEngine.Transform transform5 = parts.transform

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        transform5.set_localRotation()
		        MagicaCloth.MagicaAvatar owner3 = this.owner
		        parts.parentAvatar = owner3
		        System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = this.avatarPartsList

		        avatarPartsList.Add(parts) //(T item)

		        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict = parts.GetBoneDict()

		        System.Collections.Generic.Dictionary`2/ValueCollection<System.String,UnityEngine.Transform> values = boneDict.Values

		        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		        ulong local51 = 0

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_183B17CF1
                endif

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(local3, transform2) //(Object x, Object y)

		        if (boolean4 == False)
                    goto INSN_183B17C90
                endif

		        this.AddBone(transform, transform2, local3) //(Transform root, Transform croot, Transform bone)

		        INSN_183B17CF1:
		        local3 += 1

		        .Dispose()

		        if (constant74 != 0)
                    goto INSN_183B18521
                endif

		        if (local3 == 0)
                    goto INSN_183B17D66
                endif
		        System.Int32 -1 = 4294967295

		        INSN_183B17D66:

		        System.Collections.Generic.Dictionary`2/ValueCollection<System.String,UnityEngine.Transform> values2 = boneDict.Values

		        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()

		        System.Boolean boolean5 = .MoveNext()

		        if (boolean5 == False)
                    goto INSN_183B17E6E
                endif

		        System.Boolean boolean6 = UnityEngine.Object.op_Inequality(local3, transform2) //(Object x, Object y)

		        if (boolean6 == False)
                    goto INSN_183B17DB1
                endif

		        System.String name = local3.name

		        UnityEngine.Transform item = .Item

		        System.Int32 item2 = local3.Item
		        System.Int32 local68 = item2 + 1
		        throw new System.NullReferenceException()

		        INSN_183B17E6E:
		        local57 += 1

		        .Dispose()

		        if (constant103 != 0)
                    goto INSN_183B1853D
                endif

		        if (local57 == 0)
                    goto INSN_183B17EDB
                endif
		        System.Int32 local72 = local57 - 1

		        INSN_183B17EDB:
		        System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> dictionary = new System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform>()

		        dictionary..ctor()

		        System.Collections.Generic.Dictionary`2/ValueCollection<System.String,UnityEngine.Transform> values3 = boneDict.Values

		        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator3 = .GetEnumerator()

		        System.Boolean boolean7 = .MoveNext()

		        if (boolean7 == False)
                    goto INSN_183B18023
                endif

		        System.Boolean boolean8 = UnityEngine.Object.op_Inequality(local3, transform2) //(Object x, Object y)

		        if (boolean8 != False)
                    goto INSN_183B17FCE
                endif
		        throw new System.NullReferenceException()

		        INSN_183B17FCE:

		        System.String name2 = local3.name

		        UnityEngine.Transform item3 = .Item
		        throw new System.NullReferenceException()

		        INSN_183B18023:
		        local72 += 1
		        ulong local87 = 0

		        .Dispose()

		        if (local72 != 0)
                    goto INSN_183B1855D
                endif

		        if (local72 == 0)
                    goto INSN_183B180A1
                endif
		        System.Int32 local88 = local72 - 1
		        local72 = local88
		        if ( == 459) local72 = local88

		        INSN_183B180A1:
		        System.Int32 length = componentsInChildren.Length

		        if (local87 >= length)
                    goto INSN_183B181AA
                endif
		        UnityEngine.SkinnedMeshRenderer skinnedMeshRenderer = componentsInChildren[local87]

		        UnityEngine.Transform rootBone = skinnedMeshRenderer.rootBone

		        UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone(rootBone, dictionary) //(Transform now, Dictionary`2 boneReplaceDict)

		        skinnedMeshRenderer.rootBone = replaceBone

		        UnityEngine.Transform[] bones = skinnedMeshRenderer.bones

		        if (local87 < bones.Length)
		              = transform2.

		            UnityEngine.Transform replaceBone2 = MagicaCloth.MeshUtility.GetReplaceBone(local87, dictionary) //(Transform now, Dictionary`2 boneReplaceDict)

		            if (replaceBone2 != 0)

		                if (replaceBone2 == 0)
                            goto INSN_183B18568
                        endif
		            endif
                    
		            transform2. = replaceBone2
		            local87 += 1
		        endwhile
                
		        goto INSN_183B18598
                

		        skinnedMeshRenderer.bones = bones
		        local87 += 1

		        INSN_183B181AA:

		        System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		        System.Boolean boolean9 = .MoveNext()

		        if (boolean9 == False)
                    goto INSN_183B18226
                endif

		        local3.ChangeAvatar(dictionary) //(Dictionary`2 boneReplaceDict)

		        INSN_183B18226:
		        local72 += 1

		        .Dispose()

		        if (local72 != 0)
                    goto INSN_183B185BA
                endif

		        if (local72 == 0)
                    goto INSN_183B18296
                endif
		        System.Int32 local107 = local72 - 1
		        local72 = local107
		        if ( == 552) local72 = local107

		        INSN_183B18296:

		        if ( <= 0)
                    goto INSN_183B184A0
                endif

		        System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		        System.Boolean boolean10 = .MoveNext()

		        if (boolean10 == False)
                    goto INSN_183B18466
                endif

		        System.Boolean boolean11 = UnityEngine.Object.op_Implicit()

		        if (boolean11 == False)
                    goto INSN_183B182F0
                endif
		          = boolean10.

		        if ( == 0)
                    goto INSN_183B182F0
                endif
		        ulong local113 = 0

		        boolean10.Init()

		        System.Collections.Generic.List`1/Enumerator<T> enumerator6 = .GetEnumerator()

		        System.Boolean boolean12 = .MoveNext()

		        if (boolean12 == False)
                    goto INSN_183B183ED
                endif

		        boolean10.AddCollider(local3) //(ColliderComponent collider)

		        INSN_183B183ED:
		        local72 += 1

		        .Dispose()

		        if (local72 != 0)
                    goto INSN_183B185C5
                endif

		        if (local72 == 0)
                    goto INSN_183B182F5
                endif
		        System.Int32 local119 = local72 - 1
		        local72 = local119

		        if ( != 681)
                    goto INSN_183B182F5
                endif
		        local72 = local119

		        INSN_183B18466:

		        .Dispose()

		        if (local72 != 0)
                    goto INSN_183B185DF
                endif

		        INSN_183B184A0:

		        UnityEngine.GameObject gameObject3 = .gameObject
		        ulong local124 = 0

		        gameObject3.SetActive(local124) //(Boolean value)
		          = local124.

		        gameObject3.Invoke()
		    endif
            

		    System.Int32 instanceID = parts.GetInstanceID()
		else
		    ulong local127 = 0
		endif
        
		return local127
		throw new System.NullReferenceException()

		INSN_183B18521:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183B1853D:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183B1855D:

		INSN_183B18568:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void AddBone(UnityEngine.Transform root, UnityEngine.Transform croot, UnityEngine.Transform bone)
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict = this.boneDict

		System.String name = bone.name
		throw new System.NullReferenceException()

		if (local7 == 0)

		    UnityEngine.Transform parent = bone.parent

		    System.Boolean boolean = UnityEngine.Object.op_Implicit(parent) //(Object exists)

		    if (boolean != False)

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, croot) //(Object x, Object y)

		        if (boolean2 != False)
		            System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict2 = this.boneDict

		            System.String name2 = parent.name
		            throw new System.NullReferenceException()

		            if (local17 == 0)
		            endif
                    
		            System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict3 = this.boneDict

		            System.String name3 = parent.name

		            UnityEngine.Transform item = boneDict3.Item
		        endif
                
		        ulong local23 = 0

		        bone.SetParent(root, local23) //(Transform parent, Boolean worldPositionStays)

		        UnityEngine.Transform[] componentsInChildren = bone.GetComponentsInChildren<UnityEngine.Transform>()
		        ulong local25 = 0
		        System.Int32 length = componentsInChildren.Length

		        if (local25 >= length)
                    goto INSN_183B18959
                endif
		        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict4 = this.boneDict
		        UnityEngine.Transform transform = componentsInChildren[local25]

		        System.String name4 = transform.name
		        throw new System.NullReferenceException()

		        if (local31 != 0)
                    goto INSN_183B188F9
                endif
		        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict5 = this.boneDict

		        System.String name5 = transform.name
		        throw new System.NullReferenceException()
		        System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> boneReferenceDict = this.boneReferenceDict
		        throw new System.NullReferenceException()
		        local25 += 1

		        INSN_183B188F9:

		        System.String errorMessage = MagicaCloth.Define.GetErrorMessage(0x4E21) //(Error err)

		        System.String name6 = transform.name

		        System.String string = System.String.Format("{0} [{1}]", errorMessage, name6) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string) //(Object message)
		        local25 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void ReplaceSkinMeshRenderer(UnityEngine.SkinnedMeshRenderer skinRenderer, System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		UnityEngine.Transform rootBone = skinRenderer.rootBone

		UnityEngine.Transform replaceBone = MagicaCloth.MeshUtility.GetReplaceBone(rootBone, boneReplaceDict) //(Transform now, Dictionary`2 boneReplaceDict)

		skinRenderer.rootBone = replaceBone

		UnityEngine.Transform[] bones = skinRenderer.bones
		ulong local10 = 0
		System.Int32 length = bones.Length

		if (local10 < length)

		    UnityEngine.Transform replaceBone2 = MagicaCloth.MeshUtility.GetReplaceBone(local10, boneReplaceDict) //(Transform now, Dictionary`2 boneReplaceDict)

		    if (replaceBone2 != 0)

		        if (replaceBone2 == 0)
                    goto INSN_183B19ABD
                endif
		    endif
            
		    local10 += 1
		endif
        

		skinRenderer.bones = bones
		return
		throw new System.NullReferenceException()

		INSN_183B19ABD:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void ReplaceMagicaComponent(MagicaCloth.CoreComponent comp, System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		comp.ChangeAvatar(boneReplaceDict) //(Dictionary`2 boneReplaceDict)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void RemoveAvatarParts(MagicaCloth.MagicaAvatarParts parts)
		ulong local3 = 0
		ulong local4 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(parts, local6) //(Object x, Object y)

		if (boolean == False)
		    System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = this.avatarPartsList

		    System.Boolean boolean2 = avatarPartsList.Contains(parts) //(T item)

		    if (boolean2 != False)
		        parts.parentAvatar = local4
		        System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList2 = this.avatarPartsList

		        System.Boolean boolean3 = avatarPartsList2.Remove(parts) //(T item)
		        System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		        list..ctor()

		        UnityEngine.Transform transform = parts.transform

		        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict = parts.GetBoneDict()

		        System.Collections.Generic.Dictionary`2/ValueCollection<System.String,UnityEngine.Transform> values = boneDict.Values

		        System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 != False)
		            ulong local23 = 0

		            System.Boolean boolean5 = UnityEngine.Object.op_Equality(local3, local23) //(Object x, Object y)

		            if (boolean5 == False)

		                System.Boolean boolean6 = UnityEngine.Object.op_Inequality(local3, transform) //(Object x, Object y)

		                if (boolean6 != False)
		                    System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict2 = this.boneDict

		                    System.String name = local3.name

		                    UnityEngine.Transform item = boneDict2.Item
		                    System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> boneReferenceDict = this.boneReferenceDict

		                    System.Int32 item2 = boneReferenceDict.Item
		                    System.Int32 local33 = item2 - 1
		                    throw new System.NullReferenceException()
		                    System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> boneReferenceDict2 = this.boneReferenceDict

		                    System.Int32 item3 = boneReferenceDict2.Item

		                    if (item3 == 0)
		                        System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> boneReferenceDict3 = this.boneReferenceDict

		                        System.Boolean boolean7 = boneReferenceDict3.Remove(item) //(TKey key)
		                        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict3 = this.boneDict

		                        System.String name2 = item.name

		                        System.Boolean boolean8 = boneDict3.Remove(name2) //(TKey key)

		                        list.Add(item) //(T item)
		                    endif
                            
		                    local4 += 1

		                    .Dispose()

		                    if (constant87 != 0)
                                goto INSN_183B19920
                            endif

		                    if (local4 == 0)
                                goto INSN_183B19567
                            endif
		                    System.Int32 -1 = 4294967295

		                    INSN_183B19567:

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                    System.Boolean boolean9 = .MoveNext()

		                    if (boolean9 == False)
                                goto INSN_183B19629
                            endif

		                    System.Boolean boolean10 = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		                    if (boolean10 == False)
                                goto INSN_183B195A0
                            endif

		                    UnityEngine.GameObject gameObject = local3.gameObject

		                    UnityEngine.Object.Destroy(gameObject) //(Object obj)

		                    INSN_183B19629:
		                    local44 += 1

		                    .Dispose()

		                    if (constant115 != 0)
                                goto INSN_183B19931
                            endif

		                    if (local44 == 0)
                                goto INSN_183B1968F
                            endif
		                    System.Int32 local54 = local44 - 1

		                    INSN_183B1968F:

		                    if ( <= 0)
                                goto INSN_183B19879
                            endif

		                    System.Collections.Generic.List`1<MagicaCloth.CoreComponent> magicaComponentList = .GetMagicaComponentList()

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                    System.Boolean boolean11 = .MoveNext()

		                    if (boolean11 == False)
                                goto INSN_183B19837
                            endif
		                    ulong local60 = 0

		                    System.Boolean boolean12 = UnityEngine.Object.op_Implicit()

		                    if (boolean12 == False)
                                goto INSN_183B19700
                            endif

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		                    System.Boolean boolean13 = .MoveNext()

		                    if (boolean13 == False)
                                goto INSN_183B197C3
                            endif

		                    boolean11.RemoveCollider(local3) //(ColliderComponent collider)

		                    INSN_183B197C3:
		                    local54 += 1

		                    .Dispose()

		                    if (constant148 != 0)
                                goto INSN_183B19942
                            endif

		                    if (local54 == 0)
                                goto INSN_183B19700
                            endif
		                    System.Int32 local67 = local54 - 1
		                    local54 = local67

		                    if ( != 415)
                                goto INSN_183B19700
                            endif
		                    local54 = local67

		                    INSN_183B19837:

		                    .Dispose()

		                    if (constant156 != 0)
                                goto INSN_183B19952
                            endif

		                    INSN_183B19879:

		                    UnityEngine.GameObject gameObject2 = .gameObject
		                    ulong local71 = 0

		                    UnityEngine.Object.Destroy(gameObject2) //(Object obj)
		                      = local71.

		                    gameObject2.Invoke(local71) //(T0 arg0)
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

		                INSN_183B19920:
		                throw new System.NullReferenceException()

		                INSN_183B19931:
		                throw new System.NullReferenceException()

		                INSN_183B19942:
		                throw new System.NullReferenceException()

		                INSN_183B19952:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void RemoveAvatarParts(System.Int32 partsId)

		if (constant1 == 0)
		endif
        
		MagicaCloth.MagicaAvatarRuntime/<>c__DisplayClass20_0 enumeratorInstance = new MagicaCloth.MagicaAvatarRuntime/<>c__DisplayClass20_0()

		enumeratorInstance..ctor()
		enumeratorInstance.partsId = partsId
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = this.avatarPartsList
		System.Predicate`1<MagicaCloth.MagicaAvatarParts> predicate = new System.Predicate`1<MagicaCloth.MagicaAvatarParts>()

		predicate..ctor(enumeratorInstance, {'<RemoveAvatarParts>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		MagicaCloth.MagicaAvatarParts magicaAvatarParts = avatarPartsList.Find(predicate) //(Predicate`1 match)

		this.RemoveAvatarParts(magicaAvatarParts) //(MagicaAvatarParts parts)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarRuntime
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> dictionary = new System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform>()

		dictionary..ctor()
		this.boneDict = dictionary
		System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32>()

		dictionary2..ctor()
		this.boneReferenceDict = dictionary2
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> list = new System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts>()

		list..ctor()
		this.avatarPartsList = list
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list2 = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list2..ctor()
		this.colliderList = list2

		this.Dispose()
		return


