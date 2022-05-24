Type: MeshKey


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager/MeshKey
	System.Void .ctor(ProjectM.Presentation.Trails.MeshType meshType, System.Int32 vertexCount)
		this.MeshType = meshType
		this.VertexCount = vertexCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager/MeshKey
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)
		            System.Boolean local4 = this.VertexCount == local3
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager/MeshKey
	System.Boolean Equals(ProjectM.Presentation.Trails.TrailSystemManager/MeshKey other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = this.VertexCount == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.TrailSystemManager/MeshKey
	System.Int32 GetHashCode()
		System.Int32 vertexCount = this.VertexCount
		return vertexCount


