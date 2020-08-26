# Google Summer of Code 2020: Final Work Product Submission

**Organisation:** CERN-HSF 

**Project Mentors:** Jeff LeFevre, Ivo Jimenez, Aaron Chu, Noah Watkins

**Project Title:** Extend SkyhookDM programmable object storage with statistics, sort/aggregate or data compaction functions

**Project Page:** [https://summerofcode.withgoogle.com/projects/#6547073815543808](https://summerofcode.withgoogle.com/projects/#6547073815543808)

**Submitted by:** Aditi Gupta
## Phase-0 (Community Bonding Period):
### Objective:
To familiarise with the community, codebase and work style.
### Work done:

1.  Introduced myself to the CROSS community and had a hearty welcome.
    
2.  Familiarised with the high-level concepts and architecture of Skyhook and Ceph.
    
3.  Read up on the documentations of Apache Arrow and Google Flatbuffers which are two of the major disk storage formats used by Skyhook.
    
4.  Attempted to migrate Skyhook from Ceph Luminous (v12.2.0) to Ceph Nautilus (v14.2.11) (This was successfully completed by Ivo, thanks!)
    
5.  Replaced deprecated Arrow v0.15 functions when v0.17 was released.

### Pull Requests/Merged Code:

 1. [Merged] [https://github.com/uccross/skyhookdm-ceph/pull/82](https://github.com/uccross/skyhookdm-ceph/pull/82)  (Unused variable warning)
    
2.  [Merged] [https://github.com/uccross/skyhookdm-ceph/pull/88](https://github.com/uccross/skyhookdm-ceph/pull/88) (Fix deprecated Arrow function)
    
3.  [Merged] [https://github.com/uccross/skyhookdm-ceph/pull/97](https://github.com/uccross/skyhookdm-ceph/pull/97) (Fix finish() function in arrow builder)
    

4. [https://github.com/uccross/skyhookdm-ceph/pull/102](https://github.com/uccross/skyhookdm-ceph/pull/102) (Update skyhook to ceph-nautilus)


### Challenges faced:
1. Apache Arrow released v0.17.0 on April 20, 2020, rendering some Skyhook functions to fail as the version did not promise backward compatibility. This caused unexpected errors.

## Phase-1:
## Phase-2:
## Phase-3:
## Conclusion: