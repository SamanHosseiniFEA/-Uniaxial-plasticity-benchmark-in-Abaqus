# -Uniaxial-plasticity-benchmark-in-Abaqus
A displacement-controlled tension test checks Abaqus against the closed-form response of a bilinear elastic–plastic material. The native CAE model, input deck, extracted curve, and result-viewer image are included.

![Abaqus and closed-form reaction-force curves](force-displacement.png)

## Model

- Coupon length 50 mm along Z and cross-section 10 × 10 mm. The structured mesh has 40 C3D8 elements and 99 nodes.
- Young's modulus 200,000 MPa, Poisson ratio 0.30, initial yield stress 250 MPa, and linear isotropic hardening modulus 2,000 MPa.
- The fixed end constrains U3 and the pulled end prescribes U3 = 1 mm. Separate minimal in-plane pins prevent rigid translation and spin while allowing contraction.
- The static step uses a small-strain formulation and a monotonic displacement ramp.

## Analytical check

With axial strain ε = u/L, the uniaxial plastic strain is εₚ = max[0, (Eε − σᵧ)/(E + H)]. The stress is σ = E(ε − εₚ), and the axial force is Aσ. The elastic limit is at 0.0625 mm and 25 kN. H is the slope against **plastic strain**. The post-yield slope against total strain is EH/(E + H).

| At 1.0 mm | Abaqus | Closed form |
| --- | ---: | ---: |
| Pulled-end reaction (N) | 28,712.8711 | 28,712.8713 |
| Fixed-end reaction (N) | −28,712.8711 | −28,712.8713 |
| Axial stress (MPa) | 287.12872 | 287.12871 |

Across the initial state and 40 solved increments, the largest absolute force difference was 0.001 N when rounded to three decimal places. The two end reactions balanced to the precision of the extracted output. The final stress field is uniform for this idealized uniaxial model. The benchmark covers monotonic bilinear response.

## Reproduce

Open [coupon.cae](coupon.cae) in Abaqus/CAE and submit the `coupon` job, or copy [coupon.inp](coupon.inp) to a clean working directory and run `abaqus job=coupon input=coupon.inp interactive`. To rebuild the native files in a fresh directory, run `abaqus cae noGUI=build.py` with the path to [build.py](build.py).

Use `abaqus cae noGUI=post.py -- coupon.odb results` with the path to [post.py](post.py) to extract the force curve, check the reactions and axial stresses, and export the final axial stress contour. The included [data](force-displacement.csv) and [Abaqus contour](axial-stress.png) came from the completed run.

