Type: MagicaAvatar


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Int32 AttachAvatarParts(UnityEngine.GameObject avatarPartsPrefab, System.Action`1<UnityEngine.GameObject> instanceAction)

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(avatarPartsPrefab) //(T original)

		if (instanceAction != 0)

		    instanceAction.Invoke(gameObject) //(T obj)
		endif
        
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		MagicaCloth.MagicaAvatarParts component = gameObject.GetComponent<MagicaCloth.MagicaAvatarParts>()

		System.Int32 int32 = runtime2.AddAvatarParts(component) //(MagicaAvatarParts parts)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void DetachAvatarParts(System.Int32 partsId)
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime
		MagicaCloth.MagicaAvatarRuntime/<>c__DisplayClass20_0 enumeratorInstance = new MagicaCloth.MagicaAvatarRuntime/<>c__DisplayClass20_0()

		enumeratorInstance..ctor()
		enumeratorInstance.partsId = partsId
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = runtime2.avatarPartsList
		System.Predicate`1<MagicaCloth.MagicaAvatarParts> predicate = new System.Predicate`1<MagicaCloth.MagicaAvatarParts>()

		predicate..ctor(enumeratorInstance, {'<RemoveAvatarParts>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		MagicaCloth.MagicaAvatarParts magicaAvatarParts = avatarPartsList.Find(predicate) //(Predicate`1 match)

		runtime2.RemoveAvatarParts(magicaAvatarParts) //(MagicaAvatarParts parts)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void DetachAvatarParts(UnityEngine.GameObject avatarPartsObject)
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		MagicaCloth.MagicaAvatarParts component = avatarPartsObject.GetComponent<MagicaCloth.MagicaAvatarParts>()

		runtime2.RemoveAvatarParts(component) //(MagicaAvatarParts parts)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void DetachAvatarParts(MagicaCloth.MagicaAvatarParts parts)
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		runtime2.RemoveAvatarParts(parts) //(MagicaAvatarParts parts)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	MagicaCloth.ComponentType GetComponentType()
		return 0xFA0



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Int32 GetDataHash()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void set_DataReset(System.Boolean value)
		this.dataReset = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Boolean get_DataReset()
		System.Boolean dataReset = this.dataReset
		return dataReset



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	MagicaCloth.MagicaAvatarRuntime get_Runtime()
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime
		return runtime2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void Reset()
		this.dataReset = True
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void OnValidate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void OnInit()
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		runtime2.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void OnDispose()
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		runtime2.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void OnActive()
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		runtime2.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void OnInactive()
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		runtime2.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Int32 GetVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Int32 GetErrorVersion()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void CreateVerifyData()

		System.Int32 dataHash = this.GetDataHash()
		this.dataHash = dataHash

		System.Int32 version = this.GetVersion()
		this.dataVersion = version
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	MagicaCloth.Define/Error VerifyData()
		ulong local1 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)
		    MagicaCloth.MagicaAvatarRuntime runtime = this.runtime
		    runtime.owner = this
		    MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		    System.Collections.Generic.List`1<UnityEngine.Transform> list = runtime2.CheckOverlappingTransform()
		    ulong local7 = 0
		    return local7
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.String GetInformation()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		MagicaCloth.StaticStringBuilder.Clear()
		ulong local5 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying
		MagicaCloth.MagicaAvatarRuntime runtime = this.runtime

		if (isPlaying == False)
		    runtime.owner = this
		    MagicaCloth.MagicaAvatarRuntime runtime2 = this.runtime

		    System.Collections.Generic.List`1<UnityEngine.Transform> list = runtime2.CheckOverlappingTransform()

		    if ( > local3)
		        System.Int64 local11 = 1
		        System.Object[] local12 = new System.Object[1]

		        if ("There are duplicate game object names." != 0)

		            if (local12 == 0)
                        goto INSN_181FAD9A9
                    endif
		        endif
                
		        local12[0] = "There are duplicate game object names."

		        System.Text.StringBuilder stringBuilder = MagicaCloth.StaticStringBuilder.Append(local12) //(Object[] args)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_181FAD425
                endif
		        ulong local18 = 0

		        System.Text.StringBuilder stringBuilder2 = MagicaCloth.StaticStringBuilder.AppendLine()
		        System.Int64 local20 = 2
		        System.Object[] local21 = new System.Object[2]
		        local21[0] = "* "

		        System.String name = local2.name
		        local21[1] = name

		        System.Text.StringBuilder stringBuilder3 = MagicaCloth.StaticStringBuilder.Append(local21) //(Object[] args)

		        INSN_181FAD425:
		        local3 += 1

		        .Dispose()

		        if (constant61 != 0)
                    goto INSN_181FAD9F3
                endif

		        if (local3 == 0)
                    goto INSN_181FAD491
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 297)
                    goto INSN_181FAD51A
                endif
		    endif
            
		    System.Int64 local27 = 1
		    System.Object[] local28 = new System.Object[1]

		    if ("No problem." == 0)
                goto INSN_181FAD4D9
            endif

		    if (local28 == 0)
                goto INSN_181FAD9FE
            endif

		    INSN_181FAD4D9:
		    local28[0] = "No problem."

		    System.Text.StringBuilder stringBuilder4 = MagicaCloth.StaticStringBuilder.Append(local28) //(Object[] args)

		    INSN_181FAD51A:
		    ulong local31 = 0

		    System.Text.StringBuilder stringBuilder5 = MagicaCloth.StaticStringBuilder.AppendLine()
		    System.Int64 local33 = 2
		    System.Object[] local34 = new System.Object[2]

		    if ("Collider : " == 0)
                goto INSN_181FAD587
            endif

		    if ("Collider : " == 0)
                goto INSN_181FADA24
            endif

		    INSN_181FAD587:
		    local34[0] = "Collider : "
		    MagicaCloth.MagicaAvatarRuntime runtime3 = this.runtime
		    runtime3.owner = this
		    MagicaCloth.MagicaAvatarRuntime runtime4 = this.runtime

		    if (constant99 != 0)
                goto INSN_181FAD5F1
            endif

		    INSN_181FAD5F1:
		    ulong local37 = 0

		    System.Boolean isPlaying2 = UnityEngine.Application.isPlaying

		    if (isPlaying2 != False)
                goto INSN_181FAD620
            endif
		    MagicaCloth.MagicaAvatar owner = runtime4.owner

		    MagicaCloth.ColliderComponent[] componentsInChildren = owner.GetComponentsInChildren<MagicaCloth.ColliderComponent>()

		    INSN_181FAD620:
		    System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> colliderList = runtime4.colliderList
		    System.Int32 _size = colliderList._size

		    if (_size == 0)
                goto INSN_181FAD66B
            endif

		    if (_size == 0)
                goto INSN_181FADA50
            endif

		    INSN_181FAD66B:
		    local34[1] = _size

		    System.Text.StringBuilder stringBuilder6 = MagicaCloth.StaticStringBuilder.Append(local34) //(Object[] args)
		    ulong local45 = 0

		    System.String string = MagicaCloth.StaticStringBuilder.ToString()
		    return string
		endif
        
		runtime.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime5 = this.runtime
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList = runtime5.avatarPartsList
		System.Int64 local49 = 1
		System.Object[] local50 = new System.Object[1]

		if ("No avatar parts connected." == 0)
            goto INSN_181FAD75F
        endif

		if (local50 == 0)
            goto INSN_181FADAA0
        endif

		INSN_181FAD75F:
		local50[0] = "No avatar parts connected."
		MagicaCloth.StaticStringBuilder  = new [0]

		if ("Connection avatar parts:" == 0)
            goto INSN_181FAD7DF
        endif

		if (local50 == 0)
            goto INSN_181FADAC6
        endif

		INSN_181FAD7DF:
		local50[0] = "Connection avatar parts:"

		System.Text.StringBuilder stringBuilder7 = MagicaCloth.StaticStringBuilder.Append(local50) //(Object[] args)
		MagicaCloth.MagicaAvatarRuntime runtime6 = this.runtime
		runtime6.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime7 = this.runtime
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> avatarPartsList2 = runtime7.avatarPartsList
		System.Int32 _size2 = avatarPartsList2._size

		if (_size2 <= 0)
            goto INSN_181FAD68E
        endif
		ulong local57 = 0

		System.Text.StringBuilder stringBuilder8 = MagicaCloth.StaticStringBuilder.AppendLine()
		System.Int64 local59 = 3
		System.Object[] local60 = new System.Object[3]
		local60[0] = "    ["
		MagicaCloth.MagicaAvatarRuntime runtime8 = this.runtime
		runtime8.owner = this
		MagicaCloth.MagicaAvatarRuntime runtime9 = this.runtime

		MagicaCloth.MagicaAvatarParts avatarParts = runtime9.GetAvatarParts(local3) //(Int32 index)

		System.String name2 = avatarParts.name
		local60[1] = name2
		local60[2] = "]"

		System.Text.StringBuilder stringBuilder9 = MagicaCloth.StaticStringBuilder.Append(local60) //(Object[] args)
		local3 += 1
		throw new System.NullReferenceException()

		INSN_181FAD9A9:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()
		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> list = new System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>()

		list..ctor()
		return list



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatar
	System.Void .ctor()
		MagicaCloth.MagicaAvatarRuntime magicaAvatarRuntime = new MagicaCloth.MagicaAvatarRuntime()

		if (constant7 == 0)
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform> dictionary = new System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform>()

		dictionary..ctor()
		magicaAvatarRuntime.boneDict = dictionary
		System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32>()

		dictionary2..ctor()
		magicaAvatarRuntime.boneReferenceDict = dictionary2
		System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts> list = new System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts>()

		list..ctor()
		magicaAvatarRuntime.avatarPartsList = list
		System.Collections.Generic.List`1<MagicaCloth.ColliderComponent> list2 = new System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>()

		list2..ctor()
		magicaAvatarRuntime.colliderList = list2

		magicaAvatarRuntime.Dispose()
		this.runtime = magicaAvatarRuntime
		MagicaCloth.AvatarPartsAttachEvent avatarPartsAttachEvent = new MagicaCloth.AvatarPartsAttachEvent()

		avatarPartsAttachEvent..ctor()
		this.OnAttachParts = avatarPartsAttachEvent
		MagicaCloth.AvatarPartsDetachEvent avatarPartsDetachEvent = new MagicaCloth.AvatarPartsDetachEvent()

		avatarPartsDetachEvent..ctor()
		this.OnDetachParts = avatarPartsDetachEvent
		MagicaCloth.RuntimeStatus runtimeStatus = new MagicaCloth.RuntimeStatus()

		runtimeStatus..ctor()
		this.status = runtimeStatus
		this.calculateValue = 4294967295

		base..ctor()
		return


