Type: TileBlob


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlob
	static System.Boolean TryGetBlobType(ProjectM.Roofs.TileBlobDefinition definition, ProjectM.Roofs.TileBlobRootType& rootType, ProjectM.Terrain.OrthogonalRotation& rotation)
		System.Boolean local4 = definition != 0

		System.Boolean boolean = ProjectM.Roofs.TileBlob.TryGetBlobType()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlob
	static ProjectM.Roofs.TileBlobType GetStandardBlobType(ProjectM.Roofs.TileBlobRootType rootType)

		if (rootType <= constant1)
		    System.Byte local1 = rootType.value__
		    rootType += constant2
		    ulong local2 = 0
		    return local2
		    System.Int64 local3 = 1
		    return local3
		    System.Int64 local4 = 5
		    return local4
		    System.Int64 local5 = 7
		    return local5
		    System.Int64 local6 = 17
		    return local6
		    System.Int64 local7 = 21
		    return local7
		    System.Int64 local8 = 23
		    return local8
		    System.Int64 local9 = 29
		    return local9
		    System.Int64 local10 = 31
		    return local10
		    System.Int64 local11 = 85
		    return local11
		    System.Int64 local12 = 87
		    return local12
		    System.Int64 local13 = 95
		    return local13
		    System.Int64 local14 = 119
		    return local14
		    System.Int64 local15 = 127
		    return local15
		    System.Int64 local16 = 255
		    return local16
		endif
        

		System.String string = .ToString()

		System.String string2 = System.String.Concat("GetStandardBlobType ", string) //(String str0, String str1)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor(string2) //(String message)
		 += 167
		 += 188
		 += 209
		 += 230
		 += 204



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlob
	static System.Boolean TryGetBlobType(ProjectM.Roofs.TileBlobType blobTileType, ProjectM.Roofs.TileBlobRootType& rootType, ProjectM.Terrain.OrthogonalRotation& rotation)

		if (blobTileType > constant1)

		    if (blobTileType > constant2)

		        if (blobTileType > constant3)

		            if (blobTileType == constant4)
		                System.Int64 local3 = 1
		                return local3
		            endif
                    

		            if (blobTileType != constant5)
                        goto INSN_184BEBE87
                    endif
		            System.Int64 local4 = 1
		            return local4

		            INSN_184BEBE87:

		            if (blobTileType != constant6)
                        goto INSN_184BEC23D
                    endif
		            System.Int64 local5 = 1
		            return local5
		        endif
                

		        if (blobTileType != constant7)
                    goto INSN_184BEBEAF
                endif
		        System.Int64 local6 = 1
		        return local6

		        INSN_184BEBEAF:

		        if (blobTileType != constant8)
                    goto INSN_184BEBEC1
                endif
		        System.Int64 local7 = 1
		        return local7

		        INSN_184BEBEC1:

		        if (blobTileType != constant9)
                    goto INSN_184BEC23D
                endif
		        System.Int64 local8 = 1
		        return local8
		    endif
            

		    if (blobTileType <= constant10)
                goto INSN_184BEBF16
            endif

		    if (blobTileType != constant11)
                goto INSN_184BEBEEE
            endif
		    System.Int64 local9 = 1
		    return local9

		    INSN_184BEBEEE:

		    if (blobTileType != constant12)
                goto INSN_184BEBF00
            endif
		    System.Int64 local10 = 1
		    return local10

		    INSN_184BEBF00:

		    if (blobTileType != constant13)
                goto INSN_184BEC23D
            endif
		    System.Int64 local11 = 1
		    return local11

		    INSN_184BEBF16:

		    if (blobTileType != constant14)
                goto INSN_184BEBF28
            endif
		    System.Int64 local12 = 1
		    return local12

		    INSN_184BEBF28:

		    if (blobTileType != constant15)
                goto INSN_184BEC23D
            endif
		    System.Int64 local13 = 1
		    return local13
		endif
        

		if (blobTileType <= constant16)
            goto INSN_184BEC06E
        endif

		if (blobTileType <= constant17)
            goto INSN_184BEBFBE
        endif

		if (il2cppMethodInfo == 0)
            goto INSN_184BEBFB1
        endif

		if (il2cppMethodInfo == 0)
            goto INSN_184BEBFA4
        endif

		if (il2cppMethodInfo == 0)
            goto INSN_184BEC23D
        endif

		if (il2cppMethodInfo == 1)
            goto INSN_184BEBF97
        endif

		if (blobTileType != constant20)
            goto INSN_184BEBF81
        endif
		System.Int64 local14 = 1
		return local14

		INSN_184BEBF81:

		if (blobTileType != constant21)
            goto INSN_184BEC23D
        endif
		System.Int64 local15 = 1
		return local15

		INSN_184BEBF97:
		System.Int64 local16 = 1
		return local16

		INSN_184BEBFA4:
		System.Int64 local17 = 1
		return local17

		INSN_184BEBFB1:
		System.Int64 local18 = 1
		return local18

		INSN_184BEBFBE:

		if (blobTileType == constant22)
            goto INSN_184BEC061
        endif

		if (blobTileType == constant22)
            goto INSN_184BEC054
        endif

		if (blobTileType == constant22)
            goto INSN_184BEC23D
        endif

		if (blobTileType == constant23)
            goto INSN_184BEC047
        endif

		if (blobTileType > constant24)
            goto INSN_184BEC23D
        endif
		System.Byte local19 = blobTileType.value__
		local19 += constant25
		System.Int64 local20 = 1
		return local20
		System.Int64 local21 = 1
		return local21
		System.Int64 local22 = 1
		return local22
		System.Int64 local23 = 1
		return local23
		System.Int64 local24 = 1
		return local24

		INSN_184BEC047:
		System.Int64 local25 = 1
		return local25

		INSN_184BEC054:
		System.Int64 local26 = 1
		return local26

		INSN_184BEC061:
		System.Int64 local27 = 1
		return local27

		INSN_184BEC06E:

		if (blobTileType <= constant26)
            goto INSN_184BEC184
        endif

		if (blobTileType == constant27)
            goto INSN_184BEC177
        endif

		if (blobTileType == constant27)
            goto INSN_184BEC16A
        endif

		if (blobTileType == constant27)
            goto INSN_184BEC23D
        endif

		if (blobTileType == constant28)
            goto INSN_184BEC15D
        endif

		if (local27 > 7)
            goto INSN_184BEC0FE
        endif
		blobTileType += constant29
		System.Int64 local28 = 1
		return local28
		System.Int64 local29 = 1
		return local29
		System.Int64 local30 = 1
		return local30
		System.Int64 local31 = 1
		return local31
		System.Int64 local32 = 1
		return local32

		INSN_184BEC0FE:

		if (blobTileType > constant31)
            goto INSN_184BEC23D
        endif
		System.Byte local33 = blobTileType.value__
		blobTileType += constant29
		System.Int64 local34 = 1
		return local34
		System.Int64 local35 = 1
		return local35
		System.Int64 local36 = 1
		return local36
		System.Int64 local37 = 1
		return local37
		System.Int64 local38 = 1
		return local38

		INSN_184BEC15D:
		System.Int64 local39 = 1
		return local39

		INSN_184BEC16A:
		System.Int64 local40 = 1
		return local40

		INSN_184BEC177:
		System.Int64 local41 = 1
		return local41

		INSN_184BEC184:

		if (blobTileType > constant33)
            goto INSN_184BEC1E2
        endif
		blobTileType += constant32
		System.Int64 local42 = 1
		return local42
		System.Int64 local43 = 1
		return local43
		System.Int64 local44 = 1
		return local44
		System.Int64 local45 = 1
		return local45
		System.Int64 local46 = 1
		return local46

		INSN_184BEC1E2:

		if (blobTileType > constant34)
            goto INSN_184BEC23D
        endif
		System.Byte local47 = blobTileType.value__
		blobTileType += constant32
		System.Int64 local48 = 1
		return local48
		System.Int64 local49 = 1
		return local49
		System.Int64 local50 = 1
		return local50
		System.Int64 local51 = 1
		return local51
		System.Int64 local52 = 1
		return local52

		INSN_184BEC23D:
		ulong local53 = 0
		rootType.value__ = local53
		return local53
		local53 += 61
		local53 += 61
		blobTileType -= local53
		local53 += 61
		local53 += 61
		local53 += 61



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlob
	static ProjectM.Roofs.TileBlobDefinition TileTypeToDefinition(ProjectM.Roofs.TileBlobType tileType)
		return tileType


