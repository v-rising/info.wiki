Type: Node


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar/Node
	System.Void .ctor(Unity.Mathematics.int2 position, System.Single h, System.Single g)
		this.H = h
		this.G = g
		this.Position = position
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar/Node
	System.Single get_F()
		System.Single single = this.G
		return single



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar/Node
	System.Boolean Equals(ProjectM.Pathfinding.AStar/Node other)

		if (constant2 != local2)
		    ulong local3 = 0
		    return local3
		endif
        
		System.Boolean local4 =  == local2
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar/Node
	System.Int32 GetHashCode()
		System.Int64 local1 = constant1 * 0x83B58237
		System.UInt64 local7 = local5 * local2
		local1 += 2849577407
		local1 += local1
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.AStar/Node
	System.String ToString()
		  = this.

		System.String string = System.String.Format()
		return string


