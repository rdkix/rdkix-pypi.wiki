Welcome to the rdkix-pypi wiki!

RDKix is a renamed RDKit package, in order to keep two different RDKit version in the same Python environment.

Major changes:

1. You can use the following code to convert between `rdkit.Chem.Mol` and `rdkix.Chem.Mol`.
```
from rdkix import Chem as Chemx
from rdkit import Chem
import pickle

class ConversionError(Exception):
  pass

def to_rdkix(mol: Chem.Mol):
    Chem.SetDefaultPickleProperties(Chem.PropertyPickleOptions.AllProps)
    try:
        bx = pickle.dumps(mol)
        b = bx.replace(b'rdkit.Chem.rdchem', b'rdkix.Chem.rdchem')
        return pickle.loads(b)
    except (pickle.UnpicklingError, ModuleNotFoundError):
        raise ConversionError('Fail to convert rdkit molecule to rdkix (either rdkix is not installed or version difference is not tolerated), please use smiles/smarts instead.')

def to_rdkit(mol: Chemx.Mol):
    Chemx.SetDefaultPickleProperties(Chemx.PropertyPickleOptions.AllProps)
    try:
        bx = pickle.dumps(mol)
        b = bx.replace(b'rdkix.Chem.rdchem', b'rdkit.Chem.rdchem')
        return pickle.loads(b)
    except (pickle.UnpicklingError, ModuleNotFoundError):
        raise ConversionError('Fail to convert rdkix molecule to rdkit (either rdkit is not installed or version difference is not tolerated), please use smiles/smarts instead.')
```
