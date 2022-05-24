Type: ScaleCapeLegColliders


	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void Awake()
		System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets = this._SizeSets

		_SizeSets.Clear()

		CapeColliderSizeSet[] componentsInChildren = base.GetComponentsInChildren<CapeColliderSizeSet>(True) //(Boolean includeInactive)
		ulong local3 = 0
		System.Int32 length = componentsInChildren.Length

		if (local3 < length)
		    System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets2 = this._SizeSets
		    CapeColliderSizeSet capeColliderSizeSet = componentsInChildren[local3]

		    _SizeSets2.Add(capeColliderSizeSet) //(T item)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void Update()
		System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets = this._SizeSets
		ulong local2 = 0
		System.Int32 32 = 32

		while (local2 < )
		    ulong local3 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _SizeSets._items
		     local5 = _items[]

		    UnityEngine.GameObject gameObject = local5.gameObject
		    ulong local8 = 0

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != False)
		        System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets2 = this._SizeSets

		        if ( > local2)
		            System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets3 = this._SizeSets
		              = activeSelf.
		        endif
                
		        System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets4 = this._SizeSets
		        local2 += 1
		         += 8
		    endwhile
            

		    if (local2 == this._LastSizeSet)
                goto INSN_184BF4236
            endif

		    if (local2 == 0)
                goto INSN_184BF4178
            endif

		    if (local2 == 1)
                goto INSN_184BF40BD
            endif

		    if (local2 == 2)
                goto INSN_184BF4061
            endif

		    if (local2 != 3)
                goto INSN_184BF4236
            endif

		    this.TransferColliderSetSettings(local8, null) //(ColliderSet master, ColliderSet slave)
		    this._LastSizeSet = local2

		    INSN_184BF4061:

		    this.TransferColliderSetSettings(local8, null) //(ColliderSet master, ColliderSet slave)
		    this._LastSizeSet = local2

		    INSN_184BF40BD:
		    UnityEngine.CapsuleCollider lowerLeftLeg = this.MasterSet.LowerLeftLeg

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    INSN_184BF4178:
		    UnityEngine.CapsuleCollider lowerLeftLeg2 = this.SkinTightVariation.LowerLeftLeg

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    this.TransferIndividualColliderSettings()

		    INSN_184BF4236:
		    this._LastSizeSet = local2
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void TransferColliderSetSettings(ScaleCapeLegColliders/ColliderSet master, ScaleCapeLegColliders/ColliderSet slave)

		this.TransferIndividualColliderSettings()

		this.TransferIndividualColliderSettings()
		UnityEngine.CapsuleCollider lowerLeftLeg = slave.LowerLeftLeg
		UnityEngine.CapsuleCollider lowerLeftLeg2 = master.LowerLeftLeg

		this.TransferIndividualColliderSettings(lowerLeftLeg2, lowerLeftLeg) //(CapsuleCollider master, CapsuleCollider slave)

		this.TransferIndividualColliderSettings(lowerLeftLeg2, lowerLeftLeg) //(CapsuleCollider master, CapsuleCollider slave)

		this.TransferIndividualColliderSettings(lowerLeftLeg2, lowerLeftLeg) //(CapsuleCollider master, CapsuleCollider slave)
		return



	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void TransferIndividualColliderSettings(UnityEngine.CapsuleCollider master, UnityEngine.CapsuleCollider slave)

		System.Boolean isTrigger = master.isTrigger

		slave.isTrigger = isTrigger

		UnityEngine.PhysicMaterial material = master.material

		slave.material = material

		UnityEngine.Vector3 center = .center
		System.Single single = center.z

		slave.set_center()

		System.Single radius = master.radius

		slave.radius = radius

		System.Single height = master.height
		radius = height

		slave.height = radius

		System.Int32 direction = master.direction

		slave.direction = direction

		UnityEngine.Transform transform = slave.transform

		UnityEngine.Transform transform2 = master.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single2 = localPosition.z

		transform.set_localPosition()

		UnityEngine.Transform transform3 = slave.transform

		UnityEngine.Transform transform4 = master.transform

		UnityEngine.Quaternion localRotation = .localRotation

		transform3.set_localRotation()

		UnityEngine.Transform transform5 = slave.transform

		UnityEngine.Transform transform6 = master.transform

		UnityEngine.Vector3 localScale = .localScale
		System.Single single3 = localScale.z

		transform5.set_localScale()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void SetSize(System.Int32 size)

		if (size != 0)

		    if (size != 1)

		        if (size != 2)

		            if (size == 3)

		                this.TransferColliderSetSettings()
		                return
		            endif
                    
		        else
		        else
		        endif
                

		        this.TransferColliderSetSettings()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void ReinitialzeSizeSets()
		System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets = this._SizeSets

		_SizeSets.Clear()

		CapeColliderSizeSet[] componentsInChildren = base.GetComponentsInChildren<CapeColliderSizeSet>(True) //(Boolean includeInactive)
		ulong local3 = 0
		System.Int32 length = componentsInChildren.Length

		if (local3 < length)
		    System.Collections.Generic.List`1<CapeColliderSizeSet> _SizeSets2 = this._SizeSets
		    CapeColliderSizeSet capeColliderSizeSet = componentsInChildren[local3]

		    _SizeSets2.Add(capeColliderSizeSet) //(T item)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ScaleCapeLegColliders
	System.Void .ctor()
		System.Collections.Generic.List`1<CapeColliderSizeSet> list = new System.Collections.Generic.List`1<CapeColliderSizeSet>()

		list..ctor()
		this._SizeSets = list

		base..ctor()
		return


