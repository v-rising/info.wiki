Type: RenderMeshInfo


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean IsFlag(System.UInt32 flag)
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Void SetFlag(System.UInt32 flag, System.Boolean sw)

		if (sw == False)
		    this.flag = flag
		    return
		endif
        
		this.flag = constant1
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean IsActive()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean IsUse()

		if (constant1 <= 1)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean local2 = this.meshUseCount > 0
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean IsLinkMesh(System.Int32 index)
		return False



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean IsPause()
		return 



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean AddLinkMesh(System.Int32 renderMeshIndex, System.Int32 childMeshVertexStart, System.Int32 childMeshWeightStart, System.Int32 virtualMeshVertexStart, System.Int32 sharedVirtualMeshVertexStart)
		ulong local6 = 0

		if (constant3 > 0x10000000)

		    [instruction error - managed method being called is null]

		    if ( == childMeshVertexStart)

		        [instruction error - managed method being called is null]

		        if ( == constant1)
                    goto INSN_183BF6FA1
                endif
		    endif
            
		    local6 += 1

		    if (constant7 <= 0x10000000)
                goto INSN_183BF6FC5
            endif
		    local6 += 1

		    INSN_183BF6FA1:

		    [instruction error - managed method being called is null]
		    System.Int32 1 = 1

		    [instruction error - managed method being called is null]

		    INSN_183BF6FC5:

		    [instruction error - managed method being called is null]
		    childMeshVertexStart = childMeshWeightStart

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 1 = 1

		    [instruction error - managed method being called is null]
		    return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
	System.Boolean RemoveLinkMesh(System.Int32 renderMeshIndex, System.Int32 childMeshVertexStart, System.Int32 childMeshWeightStart, System.Int32 virtualMeshVertexStart, System.Int32 sharedVirtualMeshVertexStart)
		ulong local6 = 0

		if (constant3 > 0x10000000)

		    [instruction error - managed method being called is null]

		    if (local6 == childMeshVertexStart)

		        [instruction error - managed method being called is null]

		        if (local6 == constant1)
                    goto INSN_183BF711F
                endif
		    endif
            
		    local6 += 1
		    ulong local9 = 0
		    return local9

		    INSN_183BF711F:

		    [instruction error - managed method being called is null]
		    System.Int32 -1 = 4294967295

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local9 != 0)
                goto INSN_183BF719A
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    INSN_183BF719A:


