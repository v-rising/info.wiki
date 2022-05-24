Type: Hierarchy


	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static System.Boolean HierarchyIsValid(UnityEngine.Transform[] bones)
		System.Int32 length = bones.Length

		if (1 < length)
		    UnityEngine.Transform transform = bones[]
		    UnityEngine.Transform transform2 = bones[]

		    System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor(transform2, transform) //(Transform transform, Transform ancestor)

		    if (isAncestor != False)
		         += 1
		    endif
            
		    ulong local6 = 0
		    return local6
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static UnityEngine.Object ContainsDuplicate(UnityEngine.Object[] objects)
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 length = objects.Length

		while (local2 < length)
		    ulong local4 = 0
		    System.Int32 length2 = objects.Length

		    if (local4 < length2)

		        if (local1 != local4)
		            UnityEngine.Object object = objects[local1]
		            length = local4
		            UnityEngine.Object object2 = objects[local4]

		            System.Boolean boolean = UnityEngine.Object.op_Equality(object, object2) //(Object x, Object y)

		            if (boolean != False)
                        goto INSN_1850DB325
                    endif
		        endif
                
		        local4 += 1
		    endif
            
		    local1 += 1
		    local2 = local1
		endwhile
        
		goto INSN_1850DB34A
        
		UnityEngine.Object object3 = objects[]
		return object3

		INSN_1850DB34A:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static System.Boolean IsAncestor(UnityEngine.Transform transform, UnityEngine.Transform ancestor)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local6 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(ancestor, local6) //(Object x, Object y)

		    if (boolean2 == False)

		        UnityEngine.Transform parent = transform.parent
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(parent, local11) //(Object x, Object y)

		        if (boolean3 == False)

		            UnityEngine.Transform parent2 = transform.parent

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(parent2, ancestor) //(Object x, Object y)

		            if (boolean4 != False)
                        goto INSN_1850DBBD2
                    endif

		            UnityEngine.Transform parent3 = transform.parent

		            System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor(parent3, ancestor) //(Transform transform, Transform ancestor)
		            return isAncestor
		        endif
                
		        ulong local21 = 0
		        return local21
		    endif
            
		    return True
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static System.Boolean ContainsChild(UnityEngine.Transform transform, UnityEngine.Transform child)

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, child) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform[] componentsInChildren = transform.GetComponentsInChildren<UnityEngine.Transform>()
		    ulong local5 = 0
		    System.Int32 length = componentsInChildren.Length

		    if (local5 < length)
		        UnityEngine.Transform transform = componentsInChildren[local5]

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform, child) //(Object x, Object y)

		        if (boolean2 != False)
                    goto INSN_1850DB233
                endif
		        local5 += 1
		    endif
            
		else
		endif
        
		return True
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static System.Void AddAncestors(UnityEngine.Transform transform, UnityEngine.Transform blocker, UnityEngine.Transform[]& array)

		UnityEngine.Transform parent = transform.parent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local6) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent2, blocker) //(Object x, Object y)

		    if (boolean2 != False)

		        UnityEngine.Transform parent3 = transform.parent

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z

		        UnityEngine.Vector3 position2 = .position
		        System.Single single2 = position2.z

		        System.Boolean boolean3 = UnityEngine.Vector3.op_Inequality()

		        if (boolean3 != False)

		            UnityEngine.Transform parent4 = transform.parent

		            UnityEngine.Vector3 position3 = .position
		            System.Single single3 = position3.z

		            UnityEngine.Vector3 position4 = .position
		            System.Single single4 = position4.z

		            System.Boolean boolean4 = UnityEngine.Vector3.op_Inequality()

		            if (boolean4 != False)
		                //UNKNOWN CLASS OFFSET READ HERE
		                 += 1

		                System.Array.Resize<UnityEngine.Transform>()

		                UnityEngine.Transform parent5 = transform.parent
		                //UNKNOWN CLASS OFFSET READ HERE
		                throw new System.IndexOutOfRangeException()
		            endif
                    

		            UnityEngine.Transform parent6 = transform.parent
		        endwhile
                
		        goto INSN_1850DAF28
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static UnityEngine.Transform GetAncestor(UnityEngine.Transform transform, System.Int32 minChildCount)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local3) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform parent = transform.parent
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, local8) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local10 = 0
		        return local10
		    endif
            

		    UnityEngine.Transform parent2 = transform.parent

		    System.Int32 childCount = parent2.childCount

		    UnityEngine.Transform parent3 = transform.parent

		    if (childCount < minChildCount)

		        UnityEngine.Transform ancestor = RootMotion.Hierarchy.GetAncestor(parent3, minChildCount) //(Transform transform, Int32 minChildCount)
		        return ancestor
		    endif
            
		    ulong local19 = 0
		    return local19
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static UnityEngine.Transform GetFirstCommonAncestor(UnityEngine.Transform t1, UnityEngine.Transform t2)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(t1, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local6 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(t2, local6) //(Object x, Object y)

		    if (boolean2 == False)

		        UnityEngine.Transform parent = t1.parent
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(parent, local11) //(Object x, Object y)

		        if (boolean3 == False)

		            UnityEngine.Transform parent2 = t2.parent
		            ulong local16 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(parent2, local16) //(Object x, Object y)

		            if (boolean4 == False)

		                UnityEngine.Transform parent3 = t1.parent

		                System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor(t2, parent3) //(Transform transform, Transform ancestor)

		                UnityEngine.Transform parent4 = t1.parent

		                if (isAncestor != False)
                            goto INSN_1850DB9BD
                        endif

		                UnityEngine.Transform firstCommonAncestor = RootMotion.Hierarchy.GetFirstCommonAncestor(parent4, t2) //(Transform t1, Transform t2)
		                return firstCommonAncestor
		            endif
                    
		            ulong local26 = 0

		            INSN_1850DB9BD:
		            return local26
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static UnityEngine.Transform GetFirstCommonAncestor(UnityEngine.Transform[] transforms)

		if (transforms != 0)

		    if (transforms.Length != 0)
		        ulong local1 = 0
		        System.Int32 length = transforms.Length

		        if (local1 < length)
		            UnityEngine.Transform transform = transforms[local1]
		            ulong local5 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local5) //(Object x, Object y)

		            if (boolean == False)
		                UnityEngine.Transform transform2 = transforms[local1]

		                System.Boolean isCommonAncestor = RootMotion.Hierarchy.IsCommonAncestor(transform2, transforms) //(Transform transform, Transform[] transforms)

		                if (isCommonAncestor == False)
		                    local1 += 1
		                endif
                        
		                UnityEngine.Transform transform3 = transforms[local1]
		                return transform3
		            endif
                    
		        endif
                
		        UnityEngine.Transform local12 = transforms[0]

		        UnityEngine.Transform firstCommonAncestorRecursive = RootMotion.Hierarchy.GetFirstCommonAncestorRecursive(local12, transforms) //(Transform transform, Transform[] transforms)
		    endif
            

		    UnityEngine.Debug.LogWarning("Transforms.Length is 0.") //(Object message)
		    ulong local16 = 0
		    return local16
		endif
        

		UnityEngine.Debug.LogWarning("Transforms is null.") //(Object message)
		ulong local18 = 0
		return local18
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static UnityEngine.Transform GetFirstCommonAncestorRecursive(UnityEngine.Transform transform, UnityEngine.Transform[] transforms)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local3) //(Object x, Object y)

		if (boolean == False)

		    if (transforms != 0)

		        if (transforms.Length != 0)

		            System.Boolean isCommonAncestor = RootMotion.Hierarchy.IsCommonAncestor(transform, transforms) //(Transform transform, Transform[] transforms)

		            if (isCommonAncestor == False)

		                UnityEngine.Transform parent = transform.parent
		                ulong local10 = 0

		                System.Boolean boolean2 = UnityEngine.Object.op_Equality(parent, local10) //(Object x, Object y)

		                if (boolean2 != False)
                            goto INSN_1850DB662
                        endif

		                UnityEngine.Transform parent2 = transform.parent

		                UnityEngine.Transform firstCommonAncestorRecursive = RootMotion.Hierarchy.GetFirstCommonAncestorRecursive(parent2, transforms) //(Transform transform, Transform[] transforms)
		                return firstCommonAncestorRecursive
		            endif
                    
		            return transform
		        endif
                
		    else
		    else
		    endif
            

		    UnityEngine.Debug.LogWarning("Transform is null.") //(Object message)

		    INSN_1850DB662:
		    ulong local17 = 0
		    return local17
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	static System.Boolean IsCommonAncestor(UnityEngine.Transform transform, UnityEngine.Transform[] transforms)
		ulong local2 = 0
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local4) //(Object x, Object y)

		if (boolean == False)
		    System.Int32 length = transforms.Length

		    if (local2 < length)
		        UnityEngine.Transform transform = transforms[local2]
		        ulong local9 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform, local9) //(Object x, Object y)

		        if (boolean2 == False)
		            UnityEngine.Transform transform2 = transforms[local2]

		            System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor(transform2, transform) //(Transform transform, Transform ancestor)

		            if (isAncestor == False)
		                UnityEngine.Transform transform3 = transforms[local2]

		                System.Boolean boolean3 = UnityEngine.Object.op_Inequality(transform3, transform) //(Object x, Object y)

		                if (boolean3 != False)
                            goto INSN_1850DBDF5
                        endif
		            endif
                    
		            local2 += 1
		        endif
                

		        System.String string = .ToString()

		        System.String string2 = System.String.Concat("Transforms[", string, "] is null.") //(String str0, String str1, String str2)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        ulong local22 = 0
		        return local22
		    endif
            
		    return True
		endif
        

		UnityEngine.Debug.LogWarning("Transform is null.") //(Object message)

		INSN_1850DBDF5:
		ulong local24 = 0
		return local24
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Hierarchy
	System.Void .ctor()

		base..ctor()
		return


