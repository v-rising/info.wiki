Type: GenericPoser


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	System.Void AutoMapping()
		UnityEngine.Transform poseRoot = this.poseRoot
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(poseRoot, local3) //(Object x, Object y)
		ulong local5 = 0

		if (boolean == False)
		    RootMotion.FinalIK.GenericPoser/Map[] local6 = new RootMotion.FinalIK.GenericPoser/Map[local5]
		    this.maps = local6

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform[] componentsInChildren = transform.GetComponentsInChildren<UnityEngine.Transform>()
		    UnityEngine.Transform poseRoot2 = this.poseRoot

		    UnityEngine.Transform[] componentsInChildren2 = poseRoot2.GetComponentsInChildren<UnityEngine.Transform>()
		    System.Int32 length = componentsInChildren.Length

		    if (1 < length)
		        UnityEngine.Transform local13 = componentsInChildren[]

		        System.String name = local13.name
		        ulong local16 = 0

		        if (local16 >= componentsInChildren2.Length)
                    goto INSN_1850D1002
                endif
		        UnityEngine.Transform transform2 = componentsInChildren2[local16]

		        System.String name2 = transform2.name

		        System.Boolean boolean2 = System.String.Equals(name2, name) //(String a, String b)

		        if (boolean2 == False)
		            local16 += 1
		        endwhile
                
		        goto INSN_1850D114E
                
		        UnityEngine.Transform transform3 = componentsInChildren2[local16]

		        INSN_1850D1002:
		        ulong local23 = 0
		        ulong local25 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(local23, local25) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_1850D10BC
                endif
		          = boolean3.
		        local25 += 1

		        System.Array.Resize<RootMotion.FinalIK.GenericPoser/Map>()
		        UnityEngine.Transform local27 = componentsInChildren[]
		        RootMotion.FinalIK.GenericPoser/Map map = new RootMotion.FinalIK.GenericPoser/Map()

		        map..ctor(local27, local23) //(Transform bone, Transform target)
		          = local16.
		        throw new System.IndexOutOfRangeException()

		        INSN_1850D10BC:
		         += 1
		    endif
            

		    .StoreDefaultState()
		    return
		endif
        
		RootMotion.FinalIK.GenericPoser/Map[] local32 = new RootMotion.FinalIK.GenericPoser/Map[local5]
		this.maps = local32
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	System.Void InitiatePoser()

		this.StoreDefaultState()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	System.Void UpdatePoser()
		ulong local1 = 0

		if (local1 < )

		    if (local1 < )
		        UnityEngine.Transform poseRoot = this.poseRoot
		        ulong local4 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(poseRoot, local4) //(Object x, Object y)

		        if (boolean == False)
		            System.Single weight = this.weight
		            ulong local7 = 0
		            RootMotion.FinalIK.GenericPoser/Map[] maps = this.maps
		            System.Single local9 = weight * this.localRotationWeight
		            System.Single local10 = weight * this.localPositionWeight

		            while (local7 < maps.Length)
		                RootMotion.FinalIK.GenericPoser/Map map = maps[local7]

		                map.Update(local9, local10) //(Single localRotationWeight, Single localPositionWeight)
		                RootMotion.FinalIK.GenericPoser/Map[] maps2 = this.maps
		                local7 += 1
		            endwhile
                    
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	System.Void FixPoserTransforms()
		RootMotion.FinalIK.GenericPoser/Map[] maps = this.maps
		ulong local2 = 0

		while (local2 < maps.Length)
		    RootMotion.FinalIK.GenericPoser/Map map = maps[local2]

		    map.FixTransform()
		    RootMotion.FinalIK.GenericPoser/Map[] maps2 = this.maps
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	System.Void StoreDefaultState()
		RootMotion.FinalIK.GenericPoser/Map[] maps = this.maps
		ulong local2 = 0

		while (local2 < maps.Length)
		    RootMotion.FinalIK.GenericPoser/Map map = maps[local2]

		    map.StoreDefaultState()
		    RootMotion.FinalIK.GenericPoser/Map[] maps2 = this.maps
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	UnityEngine.Transform GetTargetNamed(System.String tName, UnityEngine.Transform[] array)
		ulong local3 = 0
		System.Int32 length = array.Length

		if (local3 < length)
		    UnityEngine.Transform transform = array[local3]

		    System.String name = transform.name

		    [instruction error - managed method being called is null]

		    if (name == 0)
		        local3 += 1
		    endif
            
		    UnityEngine.Transform transform2 = array[local3]
		    return transform2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.GenericPoser
	System.Void .ctor()

		base..ctor()
		return


