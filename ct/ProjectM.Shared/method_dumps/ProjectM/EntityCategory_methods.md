Type: EntityCategory


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityCategory
	System.Boolean IsSame(ProjectM.EntityCategory other)

		if (other == constant1)

		    if (constant1 != 0)

		        if (constant1 != 0)

		            if (constant1 != 1)
		                System.Int64 local2 = 1
		                return local2
		            endif
                    
		            System.Boolean local3 = other == this.StructureCategory
		            return local3
		        endif
                
		        System.Boolean local4 = other == this.ResourceLevel
		        return local4
		    endif
            
		    System.Boolean local5 = other == this.UnitCategory
		    return local5
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityCategory
	System.Boolean IsSameMaterial(ProjectM.EntityCategory other)
		System.Boolean local2 = other == this.MaterialCategory
		return local2


