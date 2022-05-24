Type: TileBlobDefinition


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	static ProjectM.Roofs.TileBlobDefinition FromBlobType(ProjectM.Roofs.TileBlobType blobType)
		return blobType



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	ProjectM.Roofs.TileBlobType ToBlobType()
		System.Boolean local8 = constant1 != 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	ProjectM.Roofs.TileBlobRootType GetRootType()
		ulong local2 = 0
		System.Boolean local3 = constant6 != 0

		System.Boolean boolean = ProjectM.Roofs.TileBlob.TryGetBlobType()

		if (boolean == False)
		    System.Boolean eastEdge = this.EastEdge
		    System.Boolean local13 = constant12 != local2

		    System.String string = System.String.Format("Invalid TileBlob Configuration {0}", eastEdge) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    ulong local18 = 0
		    return local18
		endif
        
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	System.Boolean TryGetBlobTypes(ProjectM.Roofs.TileBlobType& blobType, ProjectM.Roofs.TileBlobRootType& rootType, ProjectM.Terrain.OrthogonalRotation& rootRotationOffset)
		System.Boolean local11 = constant1 != 0
		blobType.value__ = 

		System.Boolean boolean = ProjectM.Roofs.TileBlob.TryGetBlobType()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	ProjectM.Roofs.TileBlobDefinition Rotate90()
		System.Boolean eastEdge = this.EastEdge
		System.Boolean westEdge = this.WestEdge
		System.Boolean southEdge = this.SouthEdge
		System.Boolean southWestCorner = this.SouthWestCorner
		System.Boolean northWestCorner = this.NorthWestCorner
		System.Boolean southEastCorner = this.SouthEastCorner
		System.Boolean northEastCorner = this.NorthEastCorner
		return westEdge



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	ProjectM.Roofs.TileBlobDefinition Rotate(ProjectM.Terrain.OrthogonalRotation rotation)

		if (rotation == 90)
		else

		    if (rotation == 180)
		    else

		        if (rotation == 270)
		        endif
                
		    endif
            
		endif
        
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.TileBlobDefinition
	System.String ToString()

		if (constant22 != 0)

		    System.Boolean boolean = System.String.Equals("", "") //(String a, String b)
		    string local3 = boolean != False ? "N" : ",N"

		    System.String string = System.String.Concat("", local3) //(String str0, String str1)
		endif
        

		if (this.NorthEastCorner == False)
            goto INSN_182CA71DC
        endif

		System.Boolean boolean2 = System.String.Equals("", "") //(String a, String b)
		string local8 = boolean2 != False ? "NE" : ",NE"

		System.String string2 = System.String.Concat("", local8) //(String str0, String str1)

		INSN_182CA71DC:

		if (this.EastEdge == False)
            goto INSN_182CA7213
        endif

		System.Boolean boolean3 = System.String.Equals(string2, "") //(String a, String b)
		string local13 = boolean3 != False ? "E" : ",E"

		System.String string3 = System.String.Concat(string2, local13) //(String str0, String str1)

		INSN_182CA7213:

		if (this.SouthEastCorner == False)
            goto INSN_182CA724A
        endif

		System.Boolean boolean4 = System.String.Equals(string3, "") //(String a, String b)
		string local18 = boolean4 != False ? "SE" : ",SE"

		System.String string4 = System.String.Concat(string3, local18) //(String str0, String str1)

		INSN_182CA724A:

		if (this.SouthEdge == False)
            goto INSN_182CA7281
        endif

		System.Boolean boolean5 = System.String.Equals(string4, "") //(String a, String b)
		string local23 = boolean5 != False ? "S" : ",S"

		System.String string5 = System.String.Concat(string4, local23) //(String str0, String str1)

		INSN_182CA7281:

		if (this.SouthWestCorner == False)
            goto INSN_182CA72B8
        endif

		System.Boolean boolean6 = System.String.Equals(string5, "") //(String a, String b)
		string local28 = boolean6 != False ? "SW" : ",SW"

		System.String string6 = System.String.Concat(string5, local28) //(String str0, String str1)

		INSN_182CA72B8:

		if (this.WestEdge == False)
            goto INSN_182CA72EF
        endif

		System.Boolean boolean7 = System.String.Equals(string6, "") //(String a, String b)
		string local33 = boolean7 != False ? "W" : ",W"

		System.String string7 = System.String.Concat(string6, local33) //(String str0, String str1)

		INSN_182CA72EF:
		System.Boolean northWestCorner = this.NorthWestCorner

		if (northWestCorner == False)
            goto INSN_182CA7328
        endif

		System.Boolean boolean8 = System.String.Equals(string7, "") //(String a, String b)
		string local39 = boolean8 != False ? "NW" : ",NW"

		System.String string8 = System.String.Concat(string7, local39) //(String str0, String str1)

		INSN_182CA7328:
		ulong local48 = 0
		System.Boolean local49 = constant63 != local48
		System.Boolean southEdge = this.SouthEdge

		System.String string9 = System.String.Format("TileBlob {0} ({1})", southEdge, string8) //(String format, Object arg0, Object arg1)
		return string9


