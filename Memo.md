```rs
        // for (n_shift, mask) in Board::SHIFT_MASK_LIST {
        //     let another_p_shifted = ntp & mask;
        //     let mut l_shift = another_p_shifted & tp << n_shift;
        //     for _ in 0..5 {
        //         l_shift |= another_p_shifted & l_shift << n_shift;
        //     }
        //     legal |= blank_board & l_shift << n_shift;

        //     let mut r_shift = another_p_shifted & tp >> n_shift;
        //     for _ in 0..5 {
        //         r_shift |= another_p_shifted & r_shift >> n_shift;
        //     }
        //     legal |= blank_board & r_shift >> n_shift;
        // }
```
