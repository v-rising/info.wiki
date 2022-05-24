Type: DressUpControl


	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void Start()

		this.Init()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void OnDestroy()
		this.avatar = 0



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void Init()
		System.Collections.Generic.List`1<MagicaCloth.DressUpControl/AvatarPartsGroup> avatarPartsGroupList = this.avatarPartsGroupList
		ulong local2 = 0
		System.Int32 32 = 32

		while (local2 < )
		    ulong local3 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = avatarPartsGroupList._items
		     local5 = _items[]
		    local5. = local2
		    UnityEngine.GameObject partsItemPrefab = this.partsItemPrefab

		    UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(partsItemPrefab) //(T original)

		    MagicaCloth.UIPartsItem component = gameObject.GetComponent<MagicaCloth.UIPartsItem>()
		      = .
		    System.Action`2<System.Int32,System.Int32> action = new System.Action`2<System.Int32,System.Int32>()

		    action..ctor(this, {'<Init>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    component.Init()

		    UnityEngine.Transform transform = gameObject.transform
		    UnityEngine.UI.VerticalLayoutGroup verticalLayoutGroup = this.verticalLayoutGroup

		    UnityEngine.Transform transform2 = verticalLayoutGroup.transform

		    transform.parentInternal = transform2

		    UnityEngine.Transform transform3 = gameObject.transform

		    UnityEngine.Vector3 one = UnityEngine.Vector3.one
		    System.Single single = one.z

		    transform3.set_localScale()
		    ulong local23 = 0

		    this.ChangeParts(local2, local23) //(Int32 id, Int32 dir)
		    System.Collections.Generic.List`1<MagicaCloth.DressUpControl/AvatarPartsGroup> avatarPartsGroupList2 = this.avatarPartsGroupList
		    local2 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void ChangeParts(System.Int32 id, System.Int32 dir)
		System.Collections.Generic.List`1<MagicaCloth.DressUpControl/AvatarPartsGroup> avatarPartsGroupList = this.avatarPartsGroupList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = avatarPartsGroupList._items
		T t = _items[id]
		  = .

		if (id != 0)
		    MagicaCloth.MagicaAvatar avatar = this.avatar

		    avatar.DetachAvatarParts(id) //(Int32 partsId)
		    t. = 0
		endif
        
		  = .
		avatarPartsGroupList += dir
		  = .
		  = dir.
		avatarPartsGroupList -= _items
		avatarPartsGroupList += _items
		t. = avatarPartsGroupList
		MagicaCloth.MagicaAvatar avatar2 = this.avatar
		ulong local10 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = dir.
		T t2 = _items[avatarPartsGroupList]

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>()
		MagicaCloth.MagicaAvatarRuntime runtime = avatar2.runtime
		runtime.owner = avatar2
		MagicaCloth.MagicaAvatarRuntime runtime2 = avatar2.runtime

		MagicaCloth.MagicaAvatarParts component = gameObject.GetComponent<MagicaCloth.MagicaAvatarParts>()

		System.Int32 int32 = runtime2.AddAvatarParts(component) //(MagicaAvatarParts parts)
		t. = int32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void Clear()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<MagicaCloth.DressUpControl/AvatarPartsGroup> avatarPartsGroupList = this.avatarPartsGroupList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    if (MoveNext != 0)
		        MagicaCloth.MagicaAvatar avatar = this.avatar

		        avatar.DetachAvatarParts()
		        local2. = local3
		    endif
            

		    .Dispose()

		    if (local10 != 0)
                goto INSN_181FA4796
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181FA4796:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void .ctor()
		System.Collections.Generic.List`1<MagicaCloth.DressUpControl/AvatarPartsGroup> list = new System.Collections.Generic.List`1<MagicaCloth.DressUpControl/AvatarPartsGroup>()

		list..ctor()
		this.avatarPartsGroupList = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.DressUpControl
	System.Void <Init>b__8_0(System.Int32 id, System.Int32 dir)

		this.ChangeParts(id, dir) //(Int32 id, Int32 dir)
		return


