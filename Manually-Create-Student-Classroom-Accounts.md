## Create the API User accounts

Run the following code on the panoptes API to create the relevant user accounts. Don't forget to copy the reporting logs out so you have a copy of the user credentials for logging in.

``` ruby
# frozen_string_literal: true

require 'securerandom'

def print_account_details(user)
  puts "login: #{user.login}, password: #{user.password}, email: #{user.email}"
end

def account_num_prefix(account_number)
  '%02d' % account_number
end

def log_account_errors(account)
  puts account.errors.full_messages
end

def find_or_build_account(login, display_name, email)
  account = User.find_or_initialize_by(login: login) do |u|
    u.login = login
    u.display_name = display_name
    u.email = email
    u.password = SecureRandom.hex(8)
    u.valid_email = false
    u.global_email_communication = false
    u.project_email_communication = false
    u.build_identity_group
  end

  return account if account.persisted?

  # log errors if account is invalid
  unless account.valid?
    log_account_errors(account)

    exit
  end

  account
end

# accounts data map
accounts_to_save = {}

# create a teacher account
accounts_to_save['teacher'] = find_or_build_account('classrooms-teacher-01', 'Classroom Teacher 01', 'teacher+classrooms@zooniverse.org')

# create the student accounts
# Can you set up 5 classrooms of 25 people each using whatever username makes sense?
# If they could be added to a classroom, owned by a teacher account, that would be fab.
# So teacher_1 with pupils class_1, class_2 etc. Thanks..
num_classrooms = (1..5).to_a
num_students = (1..25).to_a

num_classrooms.each do |classroom_number|
  # setup a class num label with 0 prefix
  class_numf = account_num_prefix(classroom_number)

  # NOTE: classroom's will be created later via education API code

  student_accounts = num_students.map do |student_number|
    # setup a student num label with 0 prefix
    student_numf = account_num_prefix(student_number)

    # create the student accounts
    login = "student-#{student_numf}-class-#{class_numf}"
    find_or_build_account(login, "Student #{student_numf} - Class #{class_numf}", "#{login}+classrooms@zooniverse.org")
  end

  # store the accounts in the hash
  accounts_to_save[class_numf] = student_accounts
end

# all the accounts should be valid but some may be persisted already if this has run before.
accounts_to_save.each do |account_type, accounts|
  puts "Saving account for: #{account_type}"
  Array.wrap(accounts).each do |account|
    raise StandardError, 'INVALID ACCOUNT WTF!' unless account.valid?

    puts 'Account is valid!'
    account.save!
  end
  puts
end; nil

# Pring the accounts details for reporting back
accounts_to_save.each do |account_type, accounts|
  puts "Saving account for: #{account_type}"
  Array.wrap(accounts).each do |account|
    print_account_details(account)
  end
  puts
end; nil

# DEBUG: CLEANUP the newly created accounts - used when testing/creating
# accounts_to_save.each do |account_type, accounts|
#   Array.wrap(accounts).each do |account|
#     account.reload
#     account.identity_group.destroy!
#     account.destroy!
#   end
# end; nil

```