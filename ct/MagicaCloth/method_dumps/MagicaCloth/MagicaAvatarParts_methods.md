Type: MagicaAvatarParts


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	MagicaCloth.ComponentType GetComponentType()
		return 0xFA1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	MagicaCloth.MagicaAvatar get_ParentAvatar()
		MagicaCloth.MagicaAvatar parentAvatar = this.parentAvatar
		return parentAvatar



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Void set_ParentAvatar(MagicaCloth.MagicaAvatar value)
		this.parentAvatar = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Boolean get_HasParent()
		MagicaCloth.MagicaAvatar parentAvatar = this.parentAvatar
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parentAvatar, local3) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Int32 get_PartsId()

		System.Int32 instanceID = base.GetInstanceID()
		return instanceID



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Void OnDestroy()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = base.gameObject
		     += 16

		    MagicaCloth.MagicaAvatarParts component = gameObject.GetComponent<MagicaCloth.MagicaAvatarParts>()

		    gameObject.RemoveAvatarParts(component) //(MagicaAvatarParts parts)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Void Dispose()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = base.gameObject
		     += 16

		    MagicaCloth.MagicaAvatarParts component = gameObject.GetComponent<MagicaCloth.MagicaAvatarParts>()

		    gameObject.RemoveAvatarParts(component) //(MagicaAvatarParts parts)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Collections.Generic.List`1<UnityEngine.Transform> CheckOverlappingTransform()
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor()
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor()

		UnityEngine.Transform[] componentsInChildren = base.GetComponentsInChildren<UnityEngine.Transform>()

		UnityEngine.Transform transform = base.transform
		ulong local6 = 0
		System.Int32 length = componentsInChildren.Length

		if (local6 < length)
		    UnityEngine.Transform transform2 = componentsInChildren[local6]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(transform2, transform) //(Object x, Object y)

		    if (boolean == False)

		        System.String name = transform2.name

		        System.Boolean boolean2 = hashSet.Contains(name) //(T item)

		        if (boolean2 == False)

		            System.String name2 = transform2.name

		            System.Boolean boolean3 = hashSet.Add(name2) //(T item)
		            local6 += 1
		        endif
                

		        list.Add(transform2) //(T item)
		    endif
            
		    local6 += 1
		endif
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> GetBoneDict()
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict = this.boneDict

		System.Int32 count = boneDict.Count
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict2 = this.boneDict

		boneDict2.Clear()

		UnityEngine.Transform[] componentsInChildren = base.GetComponentsInChildren<UnityEngine.Transform>()
		ulong local5 = 0
		System.Int32 length = componentsInChildren.Length

		if (local5 < length)
		    System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict3 = this.boneDict
		    UnityEngine.Transform transform = componentsInChildren[local5]

		    System.String name = transform.name
		    throw new System.NullReferenceException()

		    if (local11 == 0)
		        System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict4 = this.boneDict

		        System.String name2 = transform.name
		        throw new System.NullReferenceException()
		        local5 += 1
		    endif
            

		    System.String errorMessage = MagicaCloth.Define.GetErrorMessage(0x4E20) //(Error err)

		    System.String name3 = transform.name

		    System.String string = System.String.Format("{0} [{1}]", errorMessage, name3) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    local5 += 1
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> boneDict5 = this.boneDict
		return boneDict5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Collections.Generic.List`1<MagicaCloth.CoreComponent> GetMagicaComponentList()
		System.Collections.Generic.List`1<MagicaCloth.CoreComponent> magicaComponentList = this.magicaComponentList

		if (magicaComponentList == 0)

		    MagicaCloth.CoreComponent[] componentsInChildren = base.GetComponentsInChildren<MagicaCloth.CoreComponent>()
		    System.Collections.Generic.List`1<MagicaCloth.CoreComponent> list = new System.Collections.Generic.List`1<MagicaCloth.CoreComponent>()

		    list..ctor(componentsInChildren) //(IEnumerable`1 collection)
		    this.magicaComponentList = list
		endif
        
		return magicaComponentList



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Int32 GetVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Void CreateVerifyData()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	MagicaCloth.Define/Error VerifyData()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)

		    System.Collections.Generic.List`1<UnityEngine.Transform> list = this.CheckOverlappingTransform()
		    ulong local5 = 0
		    return local5
		endif
        
		ulong local6 = 0
		return local6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.String GetInformation()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		MagicaCloth.StaticStringBuilder.Clear()
		ulong local5 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)

		    System.Collections.Generic.List`1<UnityEngine.Transform> list = this.CheckOverlappingTransform()

		    if ( > local3)
		        System.Object[] local9 = new System.Object[1]

		        if ("There are duplicate game object names." != 0)

		            if (local9 == 0)
                        goto INSN_183B17526
                    endif
		        endif
                
		        local9[0] = "There are duplicate game object names."

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.Append(local9) //(Object[] args)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_183B171C5
                endif
		        ulong local15 = 0

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Object[] local17 = new System.Object[2]
		        local17[0] = "* "

		        System.String name = local2.name
		        local17[1] = name

		        System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.Append(local17) //(Object[] args)

		        INSN_183B171C5:
		        local3 += 1

		        .Dispose()

		        if (constant58 != 0)
                    goto INSN_183B17570
                endif

		        if (local3 == 0)
                    goto INSN_183B17229
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 256)
                    goto INSN_183B174EB
                endif
		    endif
            
		    System.Object[] local23 = new System.Object[1]

		    if ("No problem." == 0)
                goto INSN_183B17271
            endif

		    if (local23 == 0)
                goto INSN_183B1757B
            endif

		    INSN_183B17271:
		    local23[0] = "No problem."
		else
		    MagicaCloth.MagicaAvatar parentAvatar = this.parentAvatar

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(parentAvatar) //(Object exists)

		    if (boolean2 == False)
		        System.Object[] local27 = new System.Object[1]

		        if ("No connection." != 0)

		            if (local27 == 0)
                        goto INSN_183B175AD
                    endif
		        endif
                
		        local27[0] = "No connection."
		    else
		        System.Object[] local28 = new System.Object[1]

		        if ("Connection parent avatar:" != 0)

		            if (local28 == 0)
                        goto INSN_183B175D3
                    endif
		        endif
                
		        local28[0] = "Connection parent avatar:"

		        System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.Append(local28) //(Object[] args)
		        ulong local31 = 0

		        System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Object[] local33 = new System.Object[3]

		        if ("    [" == 0)
                    goto INSN_183B17438
                endif

		        if ("    [" == 0)
                    goto INSN_183B175F3
                endif

		        INSN_183B17438:
		        local33[0] = "    ["
		        MagicaCloth.MagicaAvatar parentAvatar2 = this.parentAvatar

		        System.String name2 = parentAvatar2.name

		        if (name2 == 0)
                    goto INSN_183B17484
                endif

		        if (name2 == 0)
                    goto INSN_183B17613
                endif

		        INSN_183B17484:
		        local33[1] = name2

		        if ("]" == 0)
                    goto INSN_183B174C8
                endif

		        if ("]" == 0)
                    goto INSN_183B17633
                endif

		        INSN_183B174C8:
		        local33[2] = "]"
		    endif
            

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.Append(local33) //(Object[] args)

		    INSN_183B174EB:
		    ulong local39 = 0

		    System.String string = MagicaCloth.StaticStringBuilder.ToString()
		    return string
		    throw new System.NullReferenceException()

		    INSN_183B17526:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarParts
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> dictionary = new System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform>()

		dictionary..ctor()
		this.boneDict = dictionary

		base..ctor()
		return


