## Symptoms
**FATAL ERROR: Multiplicity of Paramters for improper bond NRN2 HRM2 HRM2 CRN1 of 1 exceeded**

## Explanation
This has nothing to do with the force field parameter file. Most likely this is due to duplication of a group of 4 atom indices in the **IMPHI** section of the input **psf** file. 

## Solution
Modify the input **psf** file so that only one copy of the improper bond atom indices is kept.

## Specific Incidence
(author: Steven(Yuhang) Wang)

I tried to patch the arginine with **RN3** patch using the CHARMM36 topology *toppar_all36_prot_arg0.str* 
(under the *stream* folder). The following patching function was used:

    proc new_psf_pdb {output_prefix input_pdb new_segid n_patch c_patch list_topology patches} {

        #=========================================
        # Generate PSF
        #=========================================
        resetpsf
        pdbalias residue HIS HSE
        pdbalias atom ILE CD1 CD 

        set ccc 1
        set N [llength $list_topology]
        foreach topology_file $list_topology {
            puts $topology_file
            topology $topology_file
        }

        segment $new_segid {
            first $n_patch
            last  $c_patch
            pdb   $input_pdb
        }

        foreach pair $patches {
            lassign $pair resid resn
            puts $pair
            puts "resid = $resid"
            puts "patch = $resn"
            patch $resn $new_segid:$resid
        }
        
        coordpdb   $input_pdb $new_segid

        regenerate angles dihedrals


        guesscoord  ;# add missing atoms

        writepsf ${output_prefix}.psf 
        writepdb ${output_prefix}.pdb 

        resetpsf ;# delete all segments
        psfcontext reset ;# clear topology and aliases
    }

In order to only leave one copy of the improper bond, comment out this line in the **RN3** section 
of the toppar file:

    !IMPH NH2 HH21 HH22 CZ

After doing this, the new **psf** file only has one copy of the arginine improper bond left and the problem
was solved.