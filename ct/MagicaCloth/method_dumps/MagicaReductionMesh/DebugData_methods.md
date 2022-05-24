Type: DebugData


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.DebugData
	System.Void DispMeshInfo(System.String header)
		System.String[] local3 = new System.String[12]

		if (header != 0)

		    if (local3 == 0)
                goto INSN_183B10B8A
            endif
		endif
        
		local3[0] = header

		[instruction error - managed method being called is null]
		string header = local3 != 0 ? "" : "
        "

		if (header == 0)
            goto INSN_183B107D4
        endif

		if (local3 == 0)
            goto INSN_183B10BAA
        endif

		INSN_183B107D4:
		local3[1] = header

		if (" Mesh:" == 0)
            goto INSN_183B10818
        endif

		if (" Mesh:" == 0)
            goto INSN_183B10BCA
        endif

		INSN_183B10818:
		local3[2] = " Mesh:"

		MagicaReductionMesh.MeshData meshData = base.MeshData

		System.Int32 meshCount = meshData.MeshCount

		System.String string = .ToString()

		if (string == 0)
            goto INSN_183B1087E
        endif

		if (string == 0)
            goto INSN_183B10BEA
        endif

		INSN_183B1087E:
		local3[3] = string

		if (" VertexCnt:" == 0)
            goto INSN_183B108C2
        endif

		if (" VertexCnt:" == 0)
            goto INSN_183B10C0A
        endif

		INSN_183B108C2:
		local3[4] = " VertexCnt:"

		MagicaReductionMesh.MeshData meshData2 = base.MeshData

		System.Int32 vertexCount = meshData2.VertexCount

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_183B10928
        endif

		if (string2 == 0)
            goto INSN_183B10C2A
        endif

		INSN_183B10928:
		local3[5] = string2

		if (" TriangleCnt:" == 0)
            goto INSN_183B1096C
        endif

		if (" TriangleCnt:" == 0)
            goto INSN_183B10C4A
        endif

		INSN_183B1096C:
		local3[6] = " TriangleCnt:"

		MagicaReductionMesh.MeshData meshData3 = base.MeshData

		System.Int32 triangleCount = meshData3.TriangleCount

		System.String string3 = .ToString()

		if (string3 == 0)
            goto INSN_183B109D2
        endif

		if (string3 == 0)
            goto INSN_183B10C6A
        endif

		INSN_183B109D2:
		local3[7] = string3

		if (" LineCnt:" == 0)
            goto INSN_183B10A16
        endif

		if (" LineCnt:" == 0)
            goto INSN_183B10C8A
        endif

		INSN_183B10A16:
		local3[8] = " LineCnt:"

		MagicaReductionMesh.MeshData meshData4 = base.MeshData

		System.Int32 lineCount = meshData4.LineCount

		System.String string4 = .ToString()

		if (string4 == 0)
            goto INSN_183B10A7C
        endif

		if (string4 == 0)
            goto INSN_183B10CAA
        endif

		INSN_183B10A7C:
		local3[9] = string4

		if (" TetraCnt:" == 0)
            goto INSN_183B10AC0
        endif

		if (" TetraCnt:" == 0)
            goto INSN_183B10CCA
        endif

		INSN_183B10AC0:
		local3[10] = " TetraCnt:"

		MagicaReductionMesh.MeshData meshData5 = base.MeshData

		System.Int32 tetraCount = meshData5.TetraCount

		System.String string5 = .ToString()

		if (string5 == 0)
            goto INSN_183B10B26
        endif

		if (string5 == 0)
            goto INSN_183B10CEA
        endif

		INSN_183B10B26:
		local3[11] = string5

		System.String string6 = System.String.Concat(local3) //(String[] values)

		UnityEngine.Debug.Log(string6) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_183B10B8A:

		INSN_183B10BAA:

		INSN_183B10BCA:

		INSN_183B10BEA:

		INSN_183B10C0A:

		INSN_183B10C2A:

		INSN_183B10C4A:

		INSN_183B10C6A:

		INSN_183B10C8A:

		INSN_183B10CAA:

		INSN_183B10CCA:

		INSN_183B10CEA:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.DebugData
	static System.Void DebugDrawShared(MagicaReductionMesh.FinalData final, System.Boolean drawTriangle, System.Boolean drawLine, System.Boolean drawTetra, System.Boolean drawVertexNormal, System.Boolean drawVertexTangent, System.Boolean drawNumber, System.Int32 maxPolygonCount, System.Int32 layer, System.Int32 tetraIndex, System.Single tetraSize, System.Collections.Generic.List`1<System.Int32> drawNumberList, System.Single axisSize)
		. = 18446744073709551614
		ulong local13 = 0
		ulong local14 = 0

		if (final != 0)

		    MagicaReductionMesh.Utility.CalcFinalDataWorldPositionNormalTangent(final, local13, local13, local13) //(FinalData final, List`1& wposList, List`1& wnorList, List`1& wtanList)

		    if (drawTriangle != False)
		        System.Collections.Generic.List`1<System.Int32> triangles = final.triangles
		         += constant15

		        if (constant15 > 0)
		            System.Int64 local18 = 36

		            while (local13 < )
		                System.Collections.Generic.List`1<System.Int32> triangles2 = final.triangles
		                ulong local20 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                System.Collections.Generic.List`1<System.Int32> triangles3 = final.triangles
		                T[] _items = triangles2._items
		                ulong local23 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                System.Collections.Generic.List`1<System.Int32> triangles4 = final.triangles
		                ulong local26 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items2 = triangles4._items

		                if (constant21 != 0)

		                    System.Boolean boolean = .Contains(local20) //(T item)

		                    if (boolean == False)

		                        System.Boolean boolean2 = .Contains(triangles3) //(T item)

		                        if (boolean2 == False)

		                            System.Boolean boolean3 = .Contains()

		                            if (boolean3 == False)
                                        goto INSN_183B0FBDC
                                    endif
		                        endif
                                
		                        ulong local31 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                          = local13.
		                        local13 = local20
		                        System.Int32 0 = 0
		                        ulong local32 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                          = local13.
		                        ulong local33 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                          = local13.

		                        UnityEngine.Color magenta = UnityEngine.Color.magenta

		                        UnityEngine.Gizmos.set_color()

		                        UnityEngine.Gizmos.DrawLine()

		                        UnityEngine.Gizmos.DrawLine()

		                        UnityEngine.Gizmos.DrawLine()

		                        INSN_183B0FBDC:
		                        local13 += 1
		                         += 3
		                        local13 += 1
		                        local18 += 12
		                    endwhile
                            
		                    System.Int64 local41 = 36

		                    while ( != local13)

		                        UnityEngine.Color cyan = UnityEngine.Color.cyan
		                        ulong local45 = 0

		                        UnityEngine.Gizmos.set_color()
		                        System.Collections.Generic.List`1<System.Int32> lines = final.lines
		                        System.Int32 _size = lines._size
		                        _size -= local45

		                        if (_size > 0)
		                            System.Collections.Generic.List`1<System.Int32> lines2 = final.lines
		                            ulong local49 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                            System.Collections.Generic.List`1<System.Int32> lines3 = final.lines
		                            System.Int32 1 = 1
		                            ulong local52 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                            T[] _items3 = lines3._items
		                             local54 = _items3[local18]
		                            ulong local55 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                              = local13.
		                            local55 += local41
		                            ulong local56 = 0

		                            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                              = local13.

		                            UnityEngine.Gizmos.DrawLine()
		                            local13 += 2
		                            local13 += 1
		                            local18 += 8
		                        endif
                                

		                        if ( == local13)
                                    goto INSN_183B0FE6B
                                endif

		                        UnityEngine.Color green = UnityEngine.Color.green
		                        ulong local61 = 0

		                        UnityEngine.Gizmos.set_color()
		                        System.Collections.Generic.List`1<System.Int32> tetras = final.tetras
		                        System.Int32 _size2 = tetras._size
		                        _size2 += local61

		                        if (_size2 <= 0)
                                    goto INSN_183B0FE74
                                endif

		                        MagicaReductionMesh.DebugData.DrawTetra()
		                        local13 += 1
		                    else
		                        System.Int64 local64 = 36
		                    endwhile
                            
		                    goto INSN_183B0FDB8
                            
		                endif
                        
		                System.Collections.Generic.List`1<System.Int32> tetras2 = final.tetras
		                System.Int32 _size3 = tetras2._size
		                _size3 += constant15

		                if (constant70 >= _size3)
                            goto INSN_183B0FEF2
                        endif

		                UnityEngine.Color red = UnityEngine.Color.red

		                UnityEngine.Gizmos.set_color()

		                MagicaReductionMesh.DebugData.DrawTetra()

		                INSN_183B0FEF2:

		                if ( == local13)
                            goto INSN_183B10246
                        endif

		                UnityEngine.Color blue = UnityEngine.Color.blue

		                UnityEngine.Gizmos.set_color()

		                if (constant68 == 0)
                            goto INSN_183B1010A
                        endif

		                System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean4 = .MoveNext()

		                if (boolean4 == False)
                            goto INSN_183B10085
                        endif
		                ulong local78 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = local13.
		                System.Int32 0 = 0
		                ulong local79 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = local13.

		                UnityEngine.Gizmos.DrawLine()

		                INSN_183B10085:
		                local13 += 1
		                ulong local82 = 0

		                .Dispose()

		                if (local64 != 0)
                            goto INSN_183B10653
                        endif

		                if (local13 == 0)
                            goto INSN_183B10113
                        endif
		                System.Int32 -1 = 4294967295

		                if ( != 568)
                            goto INSN_183B10113
                        endif

		                INSN_183B1010A:

		                INSN_183B10113:
		                ulong local84 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = local13.
		                ulong local85 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = local13.

		                UnityEngine.Gizmos.DrawLine()
		                local82 += 1
		                local82 += 12
		            endwhile
                    
		            goto INSN_183B10141
                    

		            if ( == 0)
                        goto INSN_183B105CD
                    endif

		            UnityEngine.Color red2 = UnityEngine.Color.red

		            UnityEngine.Gizmos.set_color()

		            if (constant98 == 0)
                        goto INSN_183B1047C
                    endif

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean5 = .MoveNext()

		            if (boolean5 == False)
                        goto INSN_183B10407
                    endif
		            ulong local95 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local13.
		            System.Int32 0 = 0
		            ulong local97 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local13.
		            System.Int32 2 = 2
		             += 2

		            UnityEngine.Vector3 vector3 = UnityEngine.Vector4.op_Implicit()
		            System.Single single = vector3.z

		            UnityEngine.Gizmos.DrawLine()

		            INSN_183B10407:
		            local83 += 1
		            ulong local105 = 0

		            .Dispose()

		            if (local64 != 0)
                        goto INSN_183B10681
                    endif

		            if (local83 == 0)
                        goto INSN_183B1047C
                    endif
		            System.Int32 local106 = local83 - 1

		            if ( == 751)
                        goto INSN_183B105CD
                    endif

		            INSN_183B1047C:
		            System.Int64 local107 = 32

		            if (local105 < )
		                ulong local108 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = local13.
		                ulong local109 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = local13.

		                UnityEngine.Vector3 vector32 = UnityEngine.Vector4.op_Implicit()
		                System.Single single2 = vector32.z

		                UnityEngine.Gizmos.DrawLine()
		                local105 += 1
		                local107 += 16
		                local105 += 12
		            endwhile
                    
		            goto INSN_183B104AC
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.DebugData
	static System.Void DrawTetra(MagicaReductionMesh.FinalData final, System.Int32 tetraIndex, System.Collections.Generic.List`1<UnityEngine.Vector3> wposList, System.Single tetraSize)
		System.Collections.Generic.List`1<System.Single> tetraSizes = final.tetraSizes
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = tetraSizes._items
		T t = _items[tetraIndex]

		if (t <= tetraSize)
		    System.Collections.Generic.List`1<System.Int32> tetras = final.tetras
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<System.Int32> tetras2 = final.tetras
		    T[] _items2 = tetras._items
		    T t2 = _items2[tetraIndex]
		    System.Int32 local13 = tetraIndex + 1
		    ulong local14 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<System.Int32> tetras3 = final.tetras
		    T[] _items3 = tetras2._items
		    ulong local17 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Collections.Generic.List`1<System.Int32> tetras4 = final.tetras
		    T[] _items4 = tetras3._items
		    ulong local20 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 _size = wposList._size
		    ulong local23 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 _size2 = wposList._size
		    local23 += t2
		    ulong local26 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 _size3 = wposList._size
		    ulong local29 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 _size4 = wposList._size
		    ulong local32 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.DebugData
	static System.Void DebugDrawChild(MagicaReductionMesh.FinalData final, System.Boolean drawPosition, System.Boolean drawNormal, System.Boolean drawTriangle, System.Boolean drawNumber, System.Int32 maxVertexCount, System.Single positionSize, System.Single axisSize)
		ulong local8 = 0

		if (final != 0)

		    if (drawPosition == False)

		        if (drawNormal == False)

		            if (drawTriangle == False)
		            endif
                    

		            MagicaReductionMesh.Utility.CalcFinalDataWorldPositionNormalTangent()
		            System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshInfo> meshList = final.meshList

		            if (local8 >= )
                        goto INSN_183B0F714
                    endif

		            MagicaReductionMesh.Utility.CalcFinalDataChildWorldPositionNormalTangent()
		              = local8.

		            if (local8 >= local8)
                        goto INSN_183B0F50F
                    endif
		            ulong local11 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local8.

		            if (drawPosition == False)
                        goto INSN_183B0F455
                    endif

		            UnityEngine.Color red = UnityEngine.Color.red
		            ulong local14 = 0

		            UnityEngine.Gizmos.color = local11

		            UnityEngine.Gizmos.DrawSphere(local11, local14) //(Vector3 center, Single radius)

		            INSN_183B0F455:

		            if (drawNormal == False)
                        goto INSN_183B0F504
                    endif

		            UnityEngine.Color blue = UnityEngine.Color.blue
		            ulong local18 = 0

		            UnityEngine.Gizmos.color = local11
		            ulong local19 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local8.

		            UnityEngine.Gizmos.DrawLine(local19, local18) //(Vector3 from, Vector3 to)

		            INSN_183B0F504:
		            local8 += 1
		            local8 += 12

		            INSN_183B0F50F:

		            UnityEngine.Color magenta = UnityEngine.Color.magenta

		            UnityEngine.Gizmos.color = local19
		            System.Collections.Generic.List`1<MagicaReductionMesh.FinalData/MeshInfo> meshList2 = final.meshList
		              = magenta.

		            System.Int32[] triangles = meshList2.triangles
		            ulong local27 = 0
		            ulong local28 = 0
		            System.Int32 length = triangles.Length
		              = local30 * length
		             += constant34

		            if (local27 >= constant34)
                        goto INSN_183B0F6EB
                    endif
		            System.Int32 1 = 1
		            System.Int32 int32 = triangles[]
		            System.Int32 2 = 2
		            System.Int32 int322 = triangles[]
		            System.Int32 int323 = triangles[local28]
		            ulong local34 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local8.
		            ulong local35 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local8.
		            ulong local36 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		              = local8.
		            local36 += int322

		            UnityEngine.Gizmos.DrawLine()

		            UnityEngine.Gizmos.DrawLine()

		            UnityEngine.Gizmos.DrawLine()
		            local27 += 1
		            local28 += 3

		            INSN_183B0F6EB:
		            local8 += 1

		            INSN_183B0F714:
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.DebugData
	System.Void .ctor()

		base..ctor()
		return


