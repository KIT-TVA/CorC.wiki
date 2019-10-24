CorC for information flow is an extension of [[CorC|Home]]. CorC is a tool for an refinement-based approach allowing to specify information flow policies first and to create programs which comply to these policies by construction.

## Installation
To install the CorC tool, you can use the update site or install the plugins in this repository. Eclipse Modeling Tools in the version Neon or newer is required https://www.eclipse.org/downloads/eclipse-packages/.

### Installation with update site
1. Check out the de.tu_bs.cs.isf.ccorc.tool.update plugin in the CCorC branch
2. In Eclipse _Help > Install new software > Add... > Local > Navigate to the update site_
3. Select all features and continue the installation

### Manual installation
1. Check out all plugins in the CCorC branch
2. In de.tu-bs.cs.isf.cbc.model and in de.tu-bs.cs.isf.taxonomy.model<br>
  Open File cbcmodel.genmodel<br>
    Generate Model, Edit and Editor code

3. Install dependencies manually:<br>
  In Eclipse _Help > Install new software_<br>
  Search and install Graphiti SDK Plus<br><br>
  In Eclipse _Help > Eclipse Marketplace_<br>
  Search and install JaMoPP<br>
  Search and install Eclipse Xtext<br><br>
  Visit https://www.key-project.org/download/ and follow the introductions to install KeY (KeY-Based Eclipse Projects)

4. Create a second Eclipse Application configuration to use the editor

Instead of 3. the Installation with update site can be used, but only select the feature _DependenciesFeature_

## Usage of the editor

New graphical editor files can be created by right clicking in the explorer _New > Other > CorC > new CorC File > Next > CorC diagram and [name] and [path] > Finish_

New textual editor files can be created by right clicking in the explorer _New > Other > CorC > new CorC File > Next > CorC textual and [name] and [path] > Finish_

The CorC functionality of the editor can be seen in the following screencasts:

### Full functionality of the editor
In this video, a linear search algorithm is constructed and proven in the graphical editor<br>
https://raw.githubusercontent.com/TUBS-ISF/CorC/master/Screencasts/GraphicalLinearSearch.mp4

If this is to long, a smaller example is shown here.<br>
https://raw.githubusercontent.com/TUBS-ISF/CorC/master/Screencasts/GraphicalSimpleExample.mp4

### Proofs with the editor
To prove a program in the graphical editor, you have to right click the concrete statement, a repetition statement, or a selection statement and choose _Verify > Verify..._. The shown helper.key file has to be created manually to specify specific predicates. Instead of predicates, Java methods can also be used in specification and code in the editor. The Java class has to be in the src-folder of the project.
https://raw.githubusercontent.com/TUBS-ISF/CorC/master/Screencasts/GraphicalProve.mp4

### Using CorC for information flow
To use the information flow functionaly, you can create new secure variables by adding _Variables_ and _Variable_ from the palette, and using these variables in the program. For example, a private variables _x_ can be introduced by writing private in the _Confidentiality_ column.