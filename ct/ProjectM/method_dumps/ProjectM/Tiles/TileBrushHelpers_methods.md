Type: TileBrushHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushHelpers
	static System.Boolean IsBrushOfCategory(ProjectM.Tiles.TileBrushComponent brush, ProjectM.Tiles.TileBrushType brushCategory)
		System.Int32 local2 = brushCategory.value__
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(brush, local4) //(Object x, Object y)

		if (boolean == False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ITileBrushComponent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    UnityEngine.Component[] components = brush.GetComponents(typeFromHandle) //(Type type)
		    ulong local10 = 0
		    System.Int32 length = components.Length

		    if (local10 < length)
		        UnityEngine.Component component = components[local10]

		        if (local10 == 0)
                    goto INSN_182C2BDC7
                endif

		        if (local10 == 0)
                    goto INSN_182C2BDBB
                endif

		        if (local10 != local2)
		            local10 += 1
		        endif
                
		    else
		        ulong local14 = 0
		    endif
            
		    return local14

		    INSN_182C2BDBB:

		    INSN_182C2BDC7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileBrushHelpers
	static System.Boolean TryGetBrushCategory(ProjectM.Tiles.TileBrushComponent brush, ProjectM.Tiles.TileBrushType& tileBrushType)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(brush, local3) //(Object x, Object y)

		if (boolean == False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ITileBrushComponent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    UnityEngine.Component[] components = brush.GetComponents(typeFromHandle) //(Type type)
		    System.Int32 length = components.Length

		    if (length > 0)
		        UnityEngine.Component local10 = components[0]

		        if (components == 0)
                    goto INSN_182C2BF3D
                endif
		        tileBrushType.value__ = components
		        return True
		    endif
            
		    ulong local12 = 0
		    return local12
		    throw new System.IndexOutOfRangeException()

		    INSN_182C2BF3D:


