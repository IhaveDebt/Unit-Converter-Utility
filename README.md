# unit_converter.rb

class UnitConverter
  def self.length(value, from, to)
    conversions = {
      "m" => 1.0,
      "cm" => 100.0,
      "km" => 0.001,
      "inch" => 39.3701,
      "ft" => 3.28084
    }
    (value / conversions[from]) * conversions[to]
  end

  def self.weight(value, from, to)
    conversions = {
      "kg" => 1.0,
      "g" => 1000.0,
      "lb" => 2.20462
    }
    (value / conversions[from]) * conversions[to]
  end

  def self.temperature(value, from, to)
    case [from, to]
    when ["C", "F"] then (value * 9.0/5.0) + 32
    when ["F", "C"] then (value - 32) * 5.0/9.0
    when ["C", "K"] then value + 273.15
    when ["K", "C"] then value - 273.15
    when ["F", "K"] then (value - 32) * 5.0/9.0 + 273.15
    when ["K", "F"] then (value - 273.15) * 9.0/5.0 + 32
    else value
    end
  end
end

# CLI
loop do
  puts "\n=== Unit Converter ==="
  puts "1. Length"
  puts "2. Weight"
  puts "3. Temperature"
  puts "4. Exit"
  print "Choose option: "
  choice = gets.chomp.to_i

  case choice
  when 1
    print "Enter value: "; val = gets.chomp.to_f
    print "From unit (m, cm, km, inch, ft): "; from = gets.chomp
    print "To unit (m, cm, km, inch, ft): "; to = gets.chomp
    puts "Result: #{UnitConverter.length(val, from, to)} #{to}"
  when 2
    print "Enter value: "; val = gets.chomp.to_f
    print "From unit (kg, g, lb): "; from = gets.chomp
    print "To unit (kg, g, lb): "; to = gets.chomp
    puts "Result: #{UnitConverter.weight(val, from, to)} #{to}"
  when 3
    print "Enter value: "; val = gets.chomp.to_f
    print "From unit (C, F, K): "; from = gets.chomp
    print "To unit (C, F, K): "; to = gets.chomp
    puts "Result: #{UnitConverter.temperature(val, from, to)} #{to}"
  when 4
    puts "Goodbye! 👋"
    break
  else
    puts "Invalid option, try again."
  end
end
