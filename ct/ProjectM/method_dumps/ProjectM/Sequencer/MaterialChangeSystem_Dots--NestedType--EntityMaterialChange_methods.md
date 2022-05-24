Type: EntityMaterialChange


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange
	System.Int32 CompareTo(ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange other)

		System.Int32 int32 = .CompareTo()

		if (int32 == 0)
		    System.Int32 importance = this.Importance

		    System.Int32 int322 = .CompareTo(importance) //(Int32 value)
		endif
        
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange
	System.Boolean Equals(ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange other)

		System.Boolean boolean = System.Object.Equals()

		if (boolean != False)

		    System.Boolean boolean2 = .Equals()

		    if (boolean2 != False)
		        System.Int32 importance = other.Importance

		        if (this.Importance == importance)
		            System.Int32 importance2 = other.Importance

		            if (this.CopyNormalMap == importance2)
		                System.Int32 importance3 = other.Importance

		                if (this.CopyBaseMap == importance3)
		                    System.Boolean local11 = this.ShadowCasting == importance3
		                    return local11
		                endif
                        
		                ulong local12 = 0
		                return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj
		        local5 = obj
		        local6 = obj

		        System.Boolean boolean = System.Object.Equals()

		        if (boolean != False)

		            System.Boolean boolean2 = .Equals()

		            if (boolean2 != False)

		                if (this.Importance == local6)

		                    if (this.CopyNormalMap == local6)

		                        if (this.CopyBaseMap == local6)
		                            System.Boolean local10 = this.ShadowCasting == constant15
		                            return local10
		                        endif
                                
		                        ulong local11 = 0
		                        return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange
	System.Int32 GetHashCode()

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE
		      = boolean.
		else
		    ulong local4 = 0
		endif
        

		System.Int32 hashCode = .GetHashCode()

		System.Int32 hashCode2 = .GetHashCode()
		System.Int64 local11 = local4 * 397
		System.Int64 local12 = local11 * 397
		System.Int64 local13 = local12 * 397
		System.Int64 local14 = local13 * 397
		System.Int64 local15 = local14 * 397
		return local15
		throw new System.NullReferenceException()


