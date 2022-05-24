Type: VirtualMeshInfo


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
	System.Boolean IsFlag(System.UInt32 flag)
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
	System.Void SetFlag(System.UInt32 flag, System.Boolean sw)

		if (sw == False)
		    this.flag = flag
		    return
		endif
        
		this.flag = constant1
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
	System.Boolean IsActive()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
	System.Boolean IsUse()

		if (constant1 > 1)

		    if (this.meshUseCount > 0)
		        System.Boolean local1 = this.vertexUseCount > 0
		        return local1
		    endif
            
		    ulong local2 = 0
		    return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
	System.Boolean IsPause()
		return 


