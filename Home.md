<fieldset class="costom-fieldset">
			<legend>PERSONAL UPDATE</legend>
			<div class="large-12 columns">
				<div class="large-6 medium-6 small-12 columns">
					<label for="firstname">
						FIRST NAME
						<input type="text" name="firstname" class="firstname" id="firstname" value="<?php echo $user->firstname; ?>">
					</label>
				</div>
				<div class="large-6 medium-6 small-12 columns">
					<label for="lastname">
						GIVEN NAME
						<input type="text" name="lastname" class="lastname" id="lastname" value="<?php echo $user->lastname; ?>">
					</label>
				</div>
			</div>

			<div class="large-12 columns">
				<div class="large-6 medium-6 small-12 columns">
					<label for="firstnamekh">
						នាមត្រកូល
						<input type="text" name="firstnamekh" class="firstnamekh" id="firstnamekh" value="<?php echo $user->firstnamekh; ?>">
					</label>
				</div>
				<div class="large-6 medium-6 small-12 columns">
					<label for="lastnamekh">
						នាមខ្លួន
						<input type="text" name="lastnamekh" class="lastnamekh" id="lastnamekh" value="<?php echo $user->lastnamekh; ?>">
					</label>
				</div>
			</div>

			<div class="large-12 columns">
				<div class="large-6 medium-6 small-12 columns">
					<label for="sex">
						SEX
						<select name="sex" class="sex" id="sex">
							<option value="male" <?php if($user->sex === 'male') echo "SELECTED"; ?>>MALE</option>
							<option value="female" <?php if($user->sex === 'female') echo "SELECTED"; ?>>FEMALE</option>
						</select>
					</label>
				</div>
				<div class="large-6 medium-6 small-12 columns">
					<label for="birthdate">
						DATE OF BIRTH
						<input type="text" name="birthdate" class="birthdate" id="birthdate" value="<?php echo $user->dateofbirth; ?>">
					</label>
				</div>
			</div>

			<div class="large-12 columns">
				<div class="large-6 medium-6 small-12 columns">
					<label for="username">
						USERNAME/LOGIN
						<input type="text" name="username" class="username" id="username" value="<?php echo $user->username; ?>">
					</label>
				</div>
			</div>

			<div class="large-12 columns">
				<div class="large-6 medium-6 small-12 columns">
					<button class="button small submit-button">UPDATE</button>
				</div>
			</div>

		</fieldset>
